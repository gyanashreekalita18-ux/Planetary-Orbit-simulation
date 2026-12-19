# Planetary-Orbit-simulation
Planetary orbit simulation using Newtonian gravity and Euler-Cromer method

Objective:
To simulate the motion of a planet around the sun using Newton's law of universal gravitation and numerical integration

Physics:
The gravitational acceleration is calculated using:
```math
\vec{a}(\vec{r}) = -GM\frac{\vec{r}}{|\vec{r}|^3}
```

Numerical Method:
The Euler-Cromer method is used to update the planet's velocity and position at each time step. Velocity is updated using the current acceleration. Position is updated using new velocity

Tools used:
Python,NumPy,Matplotlb,Google Colab.

Result:
The simulation produces an elliptical orbital trajectory and an energy-versus-time plot to examine the conservation of mechanical energy

Conclusion:
The project demonstrates how Newtonian gravitational dynamics can be simulated numerically using Python 
