# Inverted-Pendulum-model-Based-control-design-for-swing-up-and-Balance-the-inverted-pendulum

Objectives:
The main objective of this project is to design and implement a control system that can:
1. To Design a swing-up strategy to drive the pendulum from its stable downward position to a 
   small neighborhood of the upright position.
2. To balance the pendulum in the unstable upright position using a suitable control law (LQR).
3. To validate the designed controller through simulation in MATLAB/Simulink.

Methodology: 
The project follows a structured approach:
1. System Modeling
 Develop the nonlinear equations of motion of the inverted pendulum using the Euler–
Lagrange formulation.
 Derive both nonlinear and linearized state-space models of the system around the upright 
equilibrium.
2. Control Design
   
● Swing-up Control:
Apply an energy-based collocated partial feedback linearization strategy to inject 
or remove energy so that the pendulum can swing up to the unstable equilibrium.
 Ensure the pendulum follows the homoclinic orbit in phase space.
 
● Balance Control:
○ Linearize the system around the upright position.
○ Design an LQR controller to stabilize the pendulum by minimizing a quadratic cost 
function involving pendulum deviation and control effort.

4. Simulation
   
● Simulate both the nonlinear model and the linear state-space model in 
MATLAB/Simulink.

● Verify the controller performance (swing-up and balance) via time response plots and state 
trajectories.



https://github.com/user-attachments/assets/633bdfe3-1c35-4bc5-8d7c-b06b677054ed





