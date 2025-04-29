# PathPlanner SPIKE — Project Introduction

PathPlanner SPIKE is an open-source project that brings a trajectory planning experience to the SPIKE Prime platform — widely used by FIRST LEGO League (FLL) teams — inspired by the powerful PathPlanner tool used in FRC.

The idea came from the PathPlanner used in FRC, which is a reference when it comes to autonomous routes. However, SPIKE Prime has different limitations (simpler hardware, Python-based language, and less precise sensors), so this project aims to adapt the core concepts of FRC to the FLL reality, while keeping everything accessible and functional.

The proposal is simple: allow any team — even with little programming experience — to visually create autonomous paths, automatically generate Python code, and run it on the robot with precision, all without relying on trial-and-error to manually place blocks or tweak coordinates.

---

## What problem are we trying to solve?

Anyone who has programmed SPIKE Prime autonomous routines knows how common it is to use commands like “go forward 20cm,” “turn 90°,” or “go back,” and to adjust those values many times until the robot gets it right. It’s tiring, time-consuming, and often unreliable. A tiny misalignment can ruin an entire round’s score.

PathPlanner SPIKE aims to change that workflow by offering a new way to create autonomous paths: you draw it on the screen, and the code is ready to run.

---

## What can the project do today?

Right now, the project already allows:

- Creating visual paths directly in the interface.

- Adding waypoints (control points) with position and heading.

- Generating Python code compatible with SPIKE Prime, ready to run on the robot.

- Saving and loading paths to edit later.

The system is still under constant improvement, but it can already be used by teams who want to try a more accurate and modern way to program autonomous routines.

---

## What’s next?

Several features are planned for upcoming versions:

- Integration of control algorithms like Pure Pursuit (still being studied and tested).

- A more intuitive interface for path editing (with smooth curves and fine adjustments).

- Customizable robot parameters (wheelbase, size, etc).

- Support for generating multiple routines in a single project.

- Multilanguage interface (starting with Portuguese and English).

- Project import/export support.

All ideas are being tracked openly on GitHub, so the community can follow progress and contribute.

---

## Project structure

So far, the project is divided into two main components:

**Trajectory Generator (Web Frontend)**  
A visual editor where users create paths. Once waypoints are defined, Python code is generated and ready to upload to the SPIKE robot.

**Execution Library (Python for SPIKE)**  
The code that runs on the robot, responsible for interpreting the trajectory, calculating distances and angles, and controlling the motors with precision.

They communicate through `.py` files that are transferred to the SPIKE hub.

---

## Will it be a web or desktop app?

This is still an open question.  
Currently, it’s being developed as a web app because it’s easy to access — any team can open it in a browser and use it. However, there are plans to explore a more advanced desktop version in the future, similar to FRC’s PathPlanner, with more control and native features.

The community can help guide this decision based on their needs, feedback, and experiences.

---

## How can I contribute?

If you're from FRC, FLL, or simply enjoy technical challenges, there are many ways to get involved:

- Test the tool and send feedback.

- Suggest improvements and open issues with ideas.

- Help with development (frontend, backend, movement algorithms...).

- Help with documentation.

- Share the project with other teams and developers.

> Everything is open on GitHub:  
🔗 https://github.com/meuNobre/Path-Planner-FRC-for-FLL