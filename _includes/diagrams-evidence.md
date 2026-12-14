### Task Diagram
To enable cooperative multitasking, the program was divided into four active tasks, each with a specified priority and period. The first two tasks are for the left and right motors and are responsible for reading from the encoders, setting motor efforts, and establishing state transition logic for course navigation. The next task is the line-following task, which uses samples from the IMU and IR sensor array to update wheel velocity setpoints used by the motor tasks for closed-loop line following. The final task is the wall detection task, which uses an ultrasonic sensor to compute the distance to the nearest obstacle and determine if a wall is within the minimum range. The task diagram for the cooperative task interface is shown below.

![Task diagram for the final implementation of the term project.]({{ '/assets/task-diagram.png' | relative_url }})

Figure 5. Task diagram showing periods, priorities, and shared data used for inter-task communication. 

As shown in Figure 5, the line task and wall task are responsible for setting Boolean flags which are shared with the motor tasks. These flags indicate external events that are detected by the sensors, such as meeting the obstacle avoidance distance threshold, line detection, black background detection, pivot completion, and lane change completion. The wall task also shares several float values with the motor tasks, including setpoint deltas for closed-loop motor control and measured heading. A detailed list of shared variables and a description of each is included in the `README.md` file in the [GitHub project repository](https://github.com/RT5x/ME-4305). 

### Motor Task State Map

The task state map shows the active motor state at each point throughout the course. This includes performing in-place pivots, lane changing, line following, straight line motion (forward and reverse), and stopping. The motor task state map for the course is shown below.

![Motor task states throughout the course.]({{ '/assets/maneuvers.png' | relative_url }})

Figure 6. Map of the course progression and corresponding motor task states at each checkpoint.

Between each state, state transitions are assigned based on flags corresponding to progress made along the course. For example, a state transition from line following to forward movement could occur when the lane change is complete and a white background is detected before entering the parking garage. Defined state transitions allow for a predictable sequence of defined behaviors and ensure the motor task behaves cooperatively. 

In the implemented task, Romi starts at Checkpoint 0 (CP#0) and begins by line following for 2 seconds, after which it transitions to perform a right lane change. After a successful lane change, it continues to line follow through CP#1 and CP#2 until the IR sensor detects a white background, corresponding to the entrance for the parking garage after CP#2. Once in the garage, Romi performs a 90-degree clockwise pivot and moves in a forward in a straight line until the wall is detected by the ultrasonic sensor. Once the calculated distance is less than the minimum threshold (4 cm), the wall detection flag is raised, which disables the ultrasonic sensor. 
Once the wall is detected, Romi performs a 90-degree pivot (counterclockwise) and continues moving forward until a valid line is detected. Line following continues until the black bar is detected by the line sensor, at which point Romi pivots by 90 degrees (counterclockwise) and drives in a straight line until the cup is placed in the correct position. 
The position of the cup is determined by tracking wheel encoder position, which provides an approximation of longitudinal displacement. Once Romi travels 500mm, Romi performs a 180-degree pivot (clockwise) and moves back to the line. Once at the line, it pivots 90-degrees and continues line following until CP#3. Once CP#3 is reached, Romi continues to line follow, and performs another 90-degree pivot before entering the loop. While in the loop, the IMU is periodically sampled to determine if the change in heading after CP#3 is greater than 90 degrees, which indicates that loop traversal is in progress. Once the measured heading is within to 180±1.7° from the reference heading, line following is temporarily disabled and Romi moves in a straight line for 200mm to exit the loop. 
After exiting the loop, Romi resumes line following once a line is detected at CP#5, after which line following continues through CP#6 until a white background is detected at CP#7. At this point, Romi pivots 45 degrees (clockwise) and reverses in a straight line to CP#8.


### Closed-Loop Motor Control
To allow for closed-loop velocity control of the motors, an inner wheel-velocity feedback loop with PI control and an outer-loop control structure were implemented. The outer-loop request changes the velocity setpoints used for the left and right wheels, while the inner-loop PI controller commands voltage requests to the motor based on the specified velocity setpoint. The block diagram from the closed-loop motor control structure is shown below.

![Block diagram for the closed-loop PI motor controller.]({{ '/assets/block-diagram.png' | relative_url }})

Figure 7. Block diagram for the closed-loop PI motor controller with saturation and anti-windup.

The closed-loop PI controller implements proportional and conditional integral (PI) control based on tuned gains provided to the controller. The logic for setpoint changes is run in the line following task, and the inner-loop controller is a separate module imported into each motor task. The velocity error is calculated as the difference between the velocity setpoint (`Ω_sp`), and the angular velocity of the corresponding wheel (`Ω_meas`). Once the error is computed, its sign is compared with the saturated actuating signal (`a_star`). If there is no saturation and the error and saturated output have the same sign, then integral action is enabled. Otherwise, integral action is disabled, which prevents windup that would occur if the integral term were to continuously accumulate during saturation. The actuating voltage is computed as the sum of the proportional and integral control terms. 

To ensure that the motor does not receive a voltage that exceeds the hardware limits of the motor driver, the commanded voltage is limited based on the maximum and minimum supply voltages of the battery (`V_min` < `V` < `V_max`). The nominal total pack voltage was measured with a digital multimeter to be `V_bat` = 7.3 V. Using this value, the saturation limits were set accordingly.

The outer-loop controller is implemented in the line task, which takes measured analog outputs from the IR sensor array and computes the lateral centroid of the chassis with respect to the center of the line. Computed centroids are used to produce updates to the wheel setpoint by adding or subtracting the change in angular velocity for each wheel required to correct for  lateral misalignment. Selection between line following mode and lane change mode for setpoint control is set by shared Boolean flags. This allows setpoint updates to be computed using line following (centroid minimization) or lane change control (yaw rate control). 

### Motor PWM Control and Observer Feedback

For controlling the speed of the DC motors, pulse-width modulation (PWM) is used to provide the motors with an average voltage as determined by the PWM duty cycle [%]. A flowchart showing the conversion of control commands into PWM outputs and the implemented observer feedback model is shown in Figure 8.

![Flowchart for the motor PWM command generation.]({{ '/assets/motor-controls.png' | relative_url }})

Figure 8. Flowchart for motor PWM control, observer feedback, and encoder angle conversion.

As shown in Figure 8, the observer state is updated based on the measured accumulated wheel position [rad] from the encoders and the limited voltage command [V] provided by the motor controller. The observer uses these two quantities to estimate the velocity of the wheel [rad/s], which it provides to the motor controller as the 'actual' wheel velocity used in the error calculation. 

The setpoint for speed control is set by the motor task, with changes made to the setpoint by the line task for line following or in-place pivots. Once the setpoint and motor velocity are determined, the motor task uses closed-loop discrete PI control to compute the required limited voltage command [V] that applied to the motor to reach the required velocity setpoint. The limited voltage command is converted to a PWM duty cycle using the battery voltage (`V_bat`) for a 100% duty cycle, and 0 V corresponding to a duty cycle of 0%. The motor task then applies the resulting PWM duty cycle to the motor and the encoder measures the position of the rotor. To calculate the wheel position, the raw encoder count is converted to revolutions by dividing by the encoder CPR (Counts Per Revolution) and the gear ratio between the motor and wheel (119.76). Once the angle is converted to radians, the accumulated angular position is provided to the observer to update the state of the velocity estimate.

### Ultrasonic Sensor Wall Detection

The wall detector task uses an ultrasonic sensor for short-range distance tracking for obstacle avoidance to prevent a collision with the wall. The flowchart for the wall detection algorithm is shown in below.

![Flowchart for the ultrasonic sensor wall detection algorithm.]({{ '/assets/ultrasonic.png' | relative_url }})

Figure 9. Flowchart for the wall detection algorithm using the ultrasonic sensor.

The wall task starts with sensor pin initialization and checks if the task is required to activate based on a shared flag. Once active, the task uses the ultrasonic sensor to send pulses and waits for the returned echo. The elapsed time between the beginning and end of each pulse is measured and the distance is computed using the speed of sound. Finally, the program checks if the computed distance is less than the minimum threshold (~4 cm), indicating that the obstacle is within range. If not, the cycle repeats until the wall is within range. Once the wall is detected, the algorithm returns to the activation check state, and ultrasonic sensor sampling is disabled.
