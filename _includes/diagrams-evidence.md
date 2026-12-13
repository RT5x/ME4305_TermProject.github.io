### Task Diagram
To enable cooperative multitasking, the program was divided into four active tasks, each with a specified priority and period. The first two tasks are for the left and right motors, respectively, which have ownership of the motors and encoders and are responsible for reading from the encoders and establishing the state transition logic for course navigation. The next task is the line-following task, which interfaces with the IMU and IR sensor array to update wheel velocity setpoints for the motor tasks for closed-loop line following. The final task is the wall detection task, which uses an ultrasonic sensor to compute distance to determine if the wall is detected in the parking garage. The task diagram for the cooperative task interface is shown below.

![Task diagram for the final implementation of the term project.]({{ '/assets/task-diagram.png' | relative_url }})

Figure 5. Task diagram showing periods, priorities, and shared data used for inter-task communication. 

As shown in Figure 5, the line task and wall task are responsible for setting several Boolean flags which are shared with the motor tasks. These flags indicate external events that are detected by the sensors, such as wall distance threshold, line detection, black background detection, pivot completion, and lane change completion. The wall task also shares several float values with the motor tasks, including the setpoint deltas for closed-loop motor control and measured heading. A detailed list of shared variables and a description of each is included in the `README.md` file in the [GitHub project repository](https://github.com/RT5x/ME-4305). 

### Motor Task State Map

The task state map shows the possible motor states at each point in the course. This includes in-place pivots, lane changing, line following, forward motion, reverse motion, and stopping. The motor task state mapping for the course is shown below.

![Motor task states throughout the course.]({{ '/assets/maneuvers.png' | relative_url }})

Figure 6. Map of the course progression and corresponding motor task states at each checkpoint.

Between each state, state transitions are assigned based on flags corresponding to the progress made along the course. For example, a state transition from line following to forward movement could occur when the lane change is complete and a white background is detected before entering the parking garage. Each transition is used to develop a predictable sequence of defined behaviors and ensure the motor task behaves cooperatively. 

In the implemented task, Romi begins by line following a set period, after it transitions to perform a right lane change.  Once it successfully performs a lane change, it continues to line sense until the IR sensor detects a white background, corresponding to the entrance for the parking garage after Checkpoint 2 (CP#2). Once in the garage, Romi performs a 90-degree clockwise in-place pivot and drives in a straight line until the wall is detected by the ultrasonic sensor. Once the calculated distance is less than the minimum threshold (4 cm), then the wall detection flag will be raised, which will disable the ultrasonic sensor. 
Once the wall is detected, Romi performs a 90-degree pivot (counterclockwise) and continues moving forward until a valid line is detected, at which point it will continue line following as it exits the parking garage. Line following continues until the black bar is detected by the line sensor, at which point Romi pivots by 90 degrees (counterclockwise) and drives in a straight line until the cup is placed in the correct position. 
The position of the cup is determined by tracking the wheel encoder position, which provides an estimate of the distance traveled in a straight line. Once Romi travels 500mm, Romi performs a 180-degree pivot (clockwise) and moves back to the line. Once at the line, it pivots 90-degrees and continues line following until Checkpoint #3. Once CP#3 is reached, Romi continues to line follow, and a flag is set indicating that the cup has been placed. Romi performs another 90-degree pivot and line follows into the loop. The IMU heading is periodically sampled to determine the deviation from the initial heading at Checkpoint #3. If the change in heading after Checkpoint #3 is greater than 90 degrees, then this indicates that loop traversal is in progress through line following. Once the measured heading is close to 180 degrees from the reference heading, line following is temporarily disabled and Romi moves in a straight line for 200mm to exit the loop. 
After the 200mm line, Romi resumes line following once a line is detected and enters Checkpoint #5, after which line following continues through the slalom until a white background is detected at Checkpoint #7. At this point, Romi pivots by 45 degrees (clockwise) and reverses in a straight line to Checkpoint #8.


### Closed-Loop Motor Control
To allow for closed-loop controller for the motors, inner wheel-velocity feedback loops and an outer-loop control structure were implemented. The outer-loop request changes the velocity setpoints used for the left and right wheels, while the inner-loop PI controller commands voltage requests to the motor based on the specified velocity setpoint. The block diagram from the closed-loop motor control structure is shown below.

![Block diagram for the closed-loop PI motor controller.]({{ '/assets/block-diagram.png' | relative_url }})

Figure 7. Block diagram for the closed-loop PI motor controller with saturation and anti-windup.

The closed-loop PI controller implements proportional and conditional integral (PI) control based on proportional and integral gains, respectively. The logic for setpoint changes is run in the line following task, and the inner-loop motor controller is a separate module that is imported into each motor task. The velocity error is calculated as the difference between the velocity setpoint (Ω_sp), and the measured angular velocity of the corresponding wheel as measured by the encoders (Ω_meas). Once the error is computed, its sign is compared with the saturated actuating signal (a*). If there is no saturation (a ≠ a*) and the error and saturated output have the same sign, then integral action is enabled. Otherwise, integral action will be set to zero (disabled), which prevents integral windup that would occur if the PI controller were to continuously accumulate actuation power from the integral term. The actuating voltage is then computed as the sum of the proportional and integral control terms. 

To ensure that the motor does not receive a voltage that exceeds the hardware limits of the motor driver, the actuating voltage is limited based on the maximum and minimum supply voltages of the battery (`V_min` < `V` < `V_max`). The nominal total pack voltage was measured with a digital multimeter to be `V_bat` = 7.3 V. Using this value, the saturation limits were set accordingly.

The outer-loop controller is implemented in the line task, which takes measured analog outputs from the IR sensor array and computes the lateral centroid of the chassis with respect to the center of the line. Computed centroids are used to produce updates to the wheel setpoints by adding or subtracting the change in angular velocity for each wheel required to correct for the lateral misalignment. Selection between line following mode and lane change mode for setpoint control is based on the value of shared Boolean flags. This allows setpoint updates to be computed using line following (centroid minimization) or lane change control (yaw rate control). 

### Motor PWM Control and Observer Feedback

For controlling the speed of the DC motors, pulse-width modulation (PWM) control is used to provide the motors with an average voltage as determined by the duty cycle [%]. A flowchart showing the conversion of control commands into PWM outputs used by the motors and the observer feedback integration is shown in Figure 8.

![Flowchart for the motor PWM command generation.]({{ '/assets/motor-controls.png' | relative_url }})

Figure 8. Flowchart for motor PWM control, observer feedback, and encoder angle conversion.

As shown in Figure 8, the observer state is updated based on the measured accumulated wheel position [rad] from the encoders, and the limited voltage command [V] provided by the motor controller. The observer uses these two quantities to estimate the velocity of the wheel [rad/s], which it provides to the motor controller as the 'actual' wheel velocity used in the error calculation. The setpoint for motor control is set in the motor task, with changes made to the setpoints by the line task for line following. Once the setpoint and motor velocity are determined, the motor task uses closed-loop discrete PI control to generate the required limited voltage command [V] that should be applied to the motor to reach the velocity setpoint. The limited voltage command is converted to a PWM duty cycle using the battery voltage (`V_bat`) as the maximum voltage corresponding to a duty cycle of 100%, and 0 V corresponding to a duty cycle of 0%. The motor driver applies the resulting PWM duty cycle to the motor, and the encoder measures the position of the rotor. To calculate the wheel position, the encoder count is converted to revolutions by dividing by the encoder CPR (Counts Per Revolution) and the gear ratio between the motor and wheel (119.76). Once the angle is converted to radians, the accumulated angular position is provided back to the observer to update the state of the velocity estimate.

### Ultrasonic Sensor Wall Detection

The wall detector task uses an ultrasonic sensor for range finding to detect the wall and prevent collisions. The flowchart for the wall detector algorithm is shown in below.

![Flowchart for the ultrasonic sensor wall detection algorithm.]({{ '/assets/ultrasonic.png' | relative_url }})

Figure 9. Flowchart for the ultrasonic sensor wall detection algorithm.

The sensor starts with pin initialization and checks if it is required to activate. Once active, the ultrasonic sensor sends ultrasonic pulses and waits for the returned echo. The program computes the elapsed time between the beginning and end of each pulse and converts the elapsed time to a computed distance using the speed of sound. Finally, the program checks if the distance is less than the minimum threshold (~4 cm), indicating that the wall has been detected. If not, the cycle repeats until the wall is detected by the ultrasonic sensor. Once the wall is detected, the algorithm returns to the activation check state, and the ultrasonic sensor is disabled.
