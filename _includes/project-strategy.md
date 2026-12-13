
### Sensors and Hardware
To accomplish these objectives, we divided the course into a series of individual maneuvers that Romi must perform in a sequence to successfully traverse the course. This includes in-place pivoting, straight line motion, line following, changing lanes, and driving in reverse. For line following, a 13-channel IR sensor was used to detect changes in reflectance between dark and light regions of the track. The Bosch BNO055 IMU was used for computing heading and yaw rate throughout the course, which was used for angular control for in-place pivoting and lane changing. Motion is achieved using two DC gearmotors from Pololu robotics, which were assembled onto the Romi chassis. For tracking distance traveled along the course, two 3-pole-pair magnetic encoders were used with the DC motors driving the wheels to estimate accumulated displacement. Finally, the HC-SR04 ultrasonic sensor was used for obstacle avoidance by calculating the distance to the nearest wall and stopping to prevent a collision. A description of the hardware and sensors used is shown in Figure 2.

![Figure 2. Hardware and sensors used for the final implementation of the term project.]({{ '/assets/hardware-sensors.png' | relative_url }})

<p style="text-align: center;">
  Figure 2. Hardware and sensors used for the final implementation of the term project.
</p>

### Goals and Challenges

The primary goal for the project is to develop a robust autonomous system and ensure Romi reaches all checkpoints repeatably and quickly. To achieve this goal, emphasis was placed on code reliability and consistent timing to ensure Romi can navigate through the course at a fast pace. For the single-core MCU, this requires using cooperative multitasking, where each task accomplishes a bounded amount of work and yields to allow the next task to execute. Tasks and timing design is discussed further detail in the Theory and Implementation section.
