---
title: Project Overview
nav_order: 2
---

The objective of this project is to develop firmware and integrate sensors for a small differential drive robot (Romi) to autonomously navigate a pre-defined course. The track consists of dark lines on a white background, which Romi uses for line-following and tracking course progress. The track also includes several obstacles which Romi must avoid, including a vertical wall and pegs in the slalom. An image of the track is shown in Figure 1.

<img src="game-track.png" width="300">
Figure 1. Course track used for the Term Project navigation.
<img src="game-track.pdf" width="300">

To accomplish these objectives, we divided the course into a series of individual maneuvers that Romi must perform in a sequence to successfully traverse the course. This includes in-place pivoting, straight line motion, line following, changing lanes, and driving in reverse. For line following, a 13-channel IR sensor was used to detect changes in reflectance between dark and light regions of the track. The Bosch BNO055 IMU was used for computing heading and yaw rate throughout the course, which was used for angular control for in-place pivoting and lane changing. Motion is achieved using two DC gearmotors from Pololu robotics, which were assembled onto the Romi chassis. For tracking distance traveled along the course, two 3-pole-pair magnetic encoders were used with the DC motors driving the wheels to estimate accumulated displacement. Finally, the HC-SR04 ultrasonic sensor was used for obstacle avoidance by calculating the distance to the nearest wall and stopping to prevent a collision. A description of the hardware and sensors used is shown in Figure 2.

<img src="hardware-sensors.png" width="700">

Figure 2. Hardware and sensors used for the final implementation of the term project.
