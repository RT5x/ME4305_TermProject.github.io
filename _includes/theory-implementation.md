# Task Structure


# State Transitions

# Line Following and Sensor Feedback

# Observer Estimator and Motor Control

A key component of the motor controller was the implementation of an observer to estimate the wheel velocity based on state feedback. The observer combines a first order model of the motor with encoder measurements and the applied voltage to estimate the system state. This allows the observer to minimize measurement noise while maintaining a relatively accurate estimate of the wheel angular velocity. To account for inaccuracies in the motor model, the state space model of the system was augmented by including a disturbance state, which is a representation of inaccuracies in the measured motor gain (𝐾𝑚). This allows the observer to correct for modeling errors in the linear state-space formulation of the system.
The observer was implemented in firmware as a dedicated module which takes in the measured encoder position and motor voltage to update the state of the estimate every time the motor task requests a control update to the motor. The observer implementation in the source code is formulated as follows:
```python
print(1)
```

# Pivoting and IMU Heading

# Wall Detection


Explain the principles behind your design and how you turned them into working code. Describe the final task structure, state transitions, feedback loops, and algorithms that mattered. For example, trace how a steering decision becomes wheel-speed requests and how the wheel controllers act on them. Include short, well-chosen code excerpts where they help explain a technique.
