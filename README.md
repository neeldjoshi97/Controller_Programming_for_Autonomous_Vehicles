# Controller Design and Programming – CMU 24-677
This repository contains the implementation of advanced control algorithms developed as part of the course [24-677: Modern Control – Theory and Design](https://www.meche.engineering.cmu.edu/education/courses/24-677.html) at [Carnegie Mellon University](https://www.cmu.edu) (CMU).

The project simulates autonomous driving for a Tesla Model 3 on a virtual replica of the road behind CMU’s campus, integrating control theory with real-world vehicle dynamics.

# 📌 Project Overview
Students were tasked with designing and implementing controllers to safely navigate a simulated vehicle through a complex environment. The final simulation was benchmarked in a competitive race organized by course instructors.

# 🔧 Key Features
- **PID** Controller with Gain-based and Pole-based tuning
- Discrete-Time Infinite Horizon **Linear Quadratic Regulator** (LQR)
- **Model Reference Adaptive Controller** (MRAC) to overcome sudden failure
- **Optimal control** strategy for trajectory tracking
- **$A^*$ Path Planning**
- Efficient **obstacle avoidance**
- **EKF SLAM** (Extended Kalman Filter – Simultaneous Localization and Mapping)

# 🛠 Software Stack
- Gets the job done with minimal stack: `Python 3.x`, `NumPy`, `SciPy`, `Matplotlib`
- Custom simulation environment (provided by course instructors)

# 📚 Learning Outcomes
This project provided hands-on experience with:
- Translating control theory into functional code
- Designing robust controllers for real-world applications
- Integrating planning and localization algorithms in autonomous systems

<figure>
    <img src="images/a_star.PNG">
    <figcaption>
    Figure 1: Results of A* path planning algorithm
    </figcaption>
</figure>

<figure>
    <img src="images/ekf.PNG">
    <figcaption>
    Figure 2: Results of EKF SLAM
    </figcaption>
</figure>

<figure>
    <img src="images/mrac.PNG">
    <figcaption>
    Figure 3: Results of MRAC on failure of quadrotor midair
    </figcaption>
</figure>

---

>⚠️ The source code for this repository is not publicly available as it was developed as part of homework assignments. To maintain academic integrity and prevent misuse, the code has been withheld to avoid potential cheating in current and future offerings of the course.

---

# 🏁 Acknowledgments
Special thanks to the instructors of 24-677 for their guidance and for organizing the simulation race that made this project both challenging and exciting.
