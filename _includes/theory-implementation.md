### Task Structure

The overall task structure of the firmware utilizes a priority scheduler to dispatch tasks designed in the spirit of cooperative multitasking. This means that each task is assigned a dedicated period and priority, where higher priority tasks are dispatched before lower priority tasks if both are ready at the same time. The scheduled tasks were created such that each individual task is solely responsible for interfacing with its task-specific hardware or sensor. The active tasks include two motor tasks, line task, and wall detection task. The two motor tasks have ownership of the left and right DC motors and encoders, respectively for speed control and tracking course progress. The line task has ownership of the IMU and IR sensor for pivoting and line following. The wall detector task has ownership of the ultrasonic sensor for computing distance to the wall to prevent collisions. This task organization structure ensures that tasks cannot overwrite data obtained from a sensor or request conflicting commands after they have been collected or requested by another task. For the final implementation, a low-priority garbage collector task was also implemented in the cooperative scheduler. The purpose of the garbage collector task is to periodically free unallocated memory in RAM to prevent memory allocation errors or memory leaks. The specified periods and priorities for each task are shown below.

Table 1. List of scheduled tasks, periods, and priorities.

| Task | Hardware Access | Priority | Period | Justification |
| --- | --- | --- | --- | --- |
| Wall Task | Ultrasonic Sensor | 3 | 20 ms | Wall detection has priority over all other tasks to ensure the ultrasonic sensor is serviced promptly to prevent a collision. |
| Left Motor Task | Left motor and encoder | 2 | 10 ms | Motor tasks have relatively high priority to coordinate timing-critical state transitions and perform frequent motor control. |
| Right Motor Task | Right motor and encoder | 2 | 10 ms | Motor tasks have relatively high priority to coordinate timing-critical state transitions and perform frequent motor control. |
| Line Task | IR Sensor and IMU | 1 | 15 ms | Line task has a medium priority to allow motor controls to execute first while periodically sampling sensors for line following and pivoting. |
| Garbage Collector Task | None | 0 | 50 ms | The garbage collector is commissioned as an idle task with the lowest priority to periodically free unused RAM. |

As shown in Table 1, the wall detection task has the highest priority (3), while the garbage collector has the lowest priority (0). Periods were determined from physical testing to minimize latency while still allowing tasks to be serviced frequently according to their specific hardware ownership.

### State Transitions

For the motor task, state transitions occur within the task to allow it to change between modes of operation (pivoting, reverse, line following, lane change, etc.). State transitions are coordinated by the motor task based on external events that occur throughout the course. An explanation of the state transition map for the course navigation is explained in further detail in the Diagrams and Evidence section.

### Line Following and Sensor Feedback

To enable accurate line following, a multi-channel IR reflectance sensor array was used to determine the averaged reading in each channel after calibration. Once the average values for each channel are computed, the lateral centroid is determined by calculating the weighted lateral position detected by the sensor. The line following controller uses the measured centroids (`y_hat`) and setpoint (`y_hat` = 0 mm) to attempt to minimize the lateral centroid such that the chassis is centered on the line. The firmware implementation of the centroid calculation is shown below.

```python
# Read from IR sensor using Analog-to-Digital Converter (ADC) and store value for each channel in array
adc_array_vals = sensor.read_values() 
y_w = 0
q = [0] * 13
w = [0] * 13 # Create arrays for weights [0 to 1]
y = [24 - i * 4 for i in range(13)] # Array representing lateral positions of sensor channels [mm]
...
for i,ai in enumerate(adc_array_vals):
    q[i] = (ai - W[i])/(B[i]-W[i]) # Compute readings from calibrated Black (B) and White (W) readings for each channel
    w[i] = min(max(q[i],0),1) # Compute weights for each channel [0 to 1]
    y_w += y[i]*w[i] # Accumulate weighted lateral positions [mm] 
if sum(w) == 0: # Check if weights sum to zero
    centroid_computed = False
    y_hat = 0
else: # Compute lateral centroid from weights  [mm]
    y_hat = y_w/sum(w)
    centroid_computed = True
```
As shown in the code above, the lateral centroid is computed from the lateral-position weighted average of the 13 sensor channels. This allows Romi to determine the centroid over the range of the sensor width (~50mm). If all channels read the same value, this indicates that a solid color is detected, and the centroid is set to zero to prevent a division by zero error. A limitation with the implemented method is that centroids are only computed  once every time the line task reads from the IR sensor. This means that task periods, latency, and forward speed have a significant impact on the responsiveness of centroid computation and line following accuracy.

### Observer Estimator and Motor Control

A key component of the motor controller was the implementation of an observer to estimate the wheel velocity based on state feedback. The observer combines a first order model of the motor with encoder measurements and the applied voltage to estimate the system state. This allows the observer to minimize measurement noise while maintaining a relatively accurate estimate of the wheel angular velocity. To account for inaccuracies in the motor model, the state space model of the system was augmented by including a disturbance state, which is a representation of inaccuracies in the measured motor gain (𝐾𝑚). This allows the observer to correct for modeling errors in the linear state-space formulation of the system.

The observer was implemented in firmware as a dedicated module which takes in the measured encoder position and motor voltage to update the state of the estimate every time the motor task requests a control update to the motor. The observer update in the source code is formulated as follows:
```python
    def update(self, voltage, theta):
        # Construct known-information vector
        # voltage = applied motor voltage [V]
        # theta = measured encoder position [rad]
        w = np.array([
            [voltage],
            [theta]
        ])
        # Calculate next observer state
        self.x_hat = (np.dot(self.Ao, self.x_hat)
                      + np.dot(self.Bo, w))
```
In the code snippet above, `Ao` and `Bo` are the discrete observer state matrices, `x_hat` is the estimated state vector, and `w` is the input vector of known information. The `update()` method is called during motor control updates to update the state of the observer estimate. The observer state matrices were determined from dedicated tuning performed on the motors to identify a sufficient set of gains to minimize encoder quantization error and maximize resolution of the step response with a fixed sample period (10 ms). To determine the accuracy of the observer velocity estimate, several step response tests were performed at low speed with the observer velocity estimate and the encoder finite difference method for estimating velocity. The velocity step responses and limited voltage commands [V] for the left motor encoder readings and estimated velocities with the tuned observer are shown below.

![Low speed step response with observer feedback.]({{ '/assets/observer-feedback-low.png' | relative_url }})

Figure 3. Closed-loop step response and limited voltage command for the left motor at low speed [2 rad/s] with computed encoder speeds (finite difference method) and observer velocity estimate.

![High-speed step response with observer feedback]({{ '/assets/observer-feedback-high.png' | relative_url }})

Figure 4. Closed-loop step response and limited voltage command for the left motor at high speed [12 rad/s] with computed encoder speeds (finite difference method) and observer velocity estimate.

As shown in the plots, using the observer estimated velocity for feedback reduces the quantization oscillation amplitude in the computed velocity throughout the step response. This is especially apparent at low speeds, where small encoder displacements between sampels correspond to large changes in the velocity computed with the finite difference method (poor vertical resolution). This shows that the observer was successful in improving the fidelity of velocity estimates and reducing encoder quantization error to improve closed-loop motor control.

### Pivoting and IMU Heading

For in-place pivots and lane changes, the Bosch BNO055 IMU was used for measuring heading [radians] and yaw rate [rad/s]. To accomplish this, the `closedloop.py` module was used to create a closed-loop PI controller with dedicated gains for heading-based pivot control. An excerpt of the pivot controller code in the line following task (`taskline.py`) is shown below. 

```python
 if (self.shared["pivot_in_progress"] and not self.shared["pivot_complete"]): # In-place pivot requested
    heading = self.imu.euler()[0] # Read current heading from IMU [rad]
    self.shared["meas_heading"] = heading # Measured heading [rad]
    step = (heading - prev_heading + pi) % (2*pi) - pi # Compute delta from previous heading [radians]
    self.shared["delta_psi"] += step # Accumulate angular heading deltas
    prev_heading = heading # Update previous heading [rad]
    e_psi = (self.shared["requested_pivot_angle"] - self.shared["meas_heading"] + pi) % (2*pi) - pi # Compute heading error from requested pivot angle [rad]
    if abs(e_psi) <= pivot_angle_tol: # Pivot complete if calculated error is within allowable tolerance
        self.shared["setpoint_delta"] = 0.0
        self.shared["pivot_complete"] = True
        self.shared["pivot_requested"] = False
        controller_pivot.reset()
    else: # Pivot incomplete, update wheel velocity setpoint delta [rad/s]
        self.shared["setpoint_delta"] = controller_pivot.actuation_signal(-e_psi)
```

After sampling heading from the IMU, the line task accumulates changes in heading and computes the error compared to the requested pivot angle (`e_psi`). The error is used by the heading controller to output `setpoint_delta`, which represents a change in angular velocity [rad/s] for the wheel. The change in setpoint is supplied as the new setpoint for the motors for in-place pivoting until the desired pivot angle is reached. Pivot completion is detected using `pivot_angle_tol`, which is the angular tolerance for heading error accepted as a complete pivot. For the final implementation, a pivot error angular tolerance of ±0.03 radians (±1.72°) was used. This value was determined through repeated tuning of the pivot controller, which provides a compromise between pivot accuracy and speed. With very tight angular tolerances, the pivot controller requires more time to position heading within the required error margin for the desired pivot angle. However, if the heading error margin is too large, the chassis may be misaligned as it progresses into the next section and miss a checkpoint. For this reason, the final heading reached following an in-place pivots must be closely aligned with the global axes since maneuvers throughout the course require accurate heading alignment to successfully transition between sections.
