
Once the system was tested and functionality was verified, demonstration videos were taken to record progress and assess navigation speed. 
[A recording of the official demonstration run](https://drive.google.com/drive/folders/1QZ6yaWRpKmJH72pDhY4ufrggPcwHhLBG?usp=sharing) was taken to verify course completion.

[Recordings of additional trials](https://drive.google.com/drive/folders/1YEgXSyf1Bh8eXgcmAbCSQ2Z4_ichedns?usp=sharing) were also taken to establish repeatability and determine the mean course completion time.

Additional Demonstration Trial 1:
<iframe
  width="560"
  height="315"
  src="https://www.youtube-nocookie.com/embed/zXPYiqfIIpg"
  title="Project Demonstration - Trial 1"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowfullscreen>
</iframe>
Additional Demonstration Trial 2:
<iframe
  width="560"
  height="315"
  src="https://www.youtube-nocookie.com/embed/6QSoiZG8FJI"
  title="Project Demonstration - Trial 2"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowfullscreen>
</iframe>
Additional Demonstration Trial 3:
<iframe
  width="560"
  height="315"
  src="https://www.youtube-nocookie.com/embed/WNGO13G-xmQ"
  title="Project Demonstration - Trial 3"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowfullscreen>
</iframe>


As shown in the recorded demonstrations, Romi was able to successfully navigate to all required checkpoints (CP#0 - CP#8) throughout the course with an average completion time of 44 seconds. However, in the official run, a collision was observed in the parking garage that had to be manually corrected for Romi to continue the course. This likely occurred due to running the trial immediately after powering on the MCU, where voltage drift on floating ADC pins could have prevented detection of the white background using the analog outputs from the IR sensor. A second official run was conducted after performing a soft reset of the MCU, and the expected behavior was verified, as shown in the additional demonstration videos above.

At this stage of development, the primary factor which limits traversal speed is line following and detection. At high speeds (wheel velocities > 12 rad/s), the IR sensor loses track of the line or fails to detect a change in contrast due to a rapid change as it moves over a dark region. This could be addressed by optimizing timing and reducing the latency of the line following task to allow it to sample the IR sensor more frequently. Using a wider sensor array would also help to establish a wider range of acceptable turning radii, which would allow for more repeatable line capture after transitioning between lines at high speeds.

