# Task Structure


# State Transitions

# Line Following and Sensor Feedback

# Observer Estimator and Motor Control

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
In the code snipped above, `Ao` and `Bo` are the discrete observer state matrices, `x_hat` is the estimated state vector, and `w` is the input vector of known information. The `update()` method is called during motor control updates to update the state of the observer estimate. The observer state matrices were determined from dedicated tuning performed on the motors to identify a sufficient set of gains to minimize encoder quantization error and maximize resolution of the step response with a fixed sample period (10 ms). To determine the accuracy of the observer velocity estimate, several step response tests were performed at low speed with the observer velocity estimate and the encoder finite difference method for estimating velocity. The step response for the left motor step response with the tuned observer is shown below.
![Low speed step response with observer feedback.]({{ '/assets/observer-feedback-low.png' | relative_url }})
![High-speed step response with observer feedback]({{ '/assets/observer-feedback-high.png' | relative_url }})
Velocity step responses with finite difference method from encoder counts and estimated velocity from the tuned disturbance observer.

As shown in the plot, using the observer estimated velocity for feedback reduces the quantization oscillation amplitude in the computed velocity throughout the step response. This shows that the observer was successful in improving the fidelity of velocity estimates and reducing encoder quantization error to improve closed-loop motor control.

# Pivoting and IMU Heading

# Wall Detection


Explain the principles behind your design and how you turned them into working code. Describe the final task structure, state transitions, feedback loops, and algorithms that mattered. For example, trace how a steering decision becomes wheel-speed requests and how the wheel controllers act on them. Include short, well-chosen code excerpts where they help explain a technique.
