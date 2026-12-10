Welcome to the FlightSim wiki!

This simulator was built for control and estimation research for fixed-winged aircraft at the University of Minnesota. The simulator is built around low-speed UAV aircraft but has also been used for hypersonic vehicle simulation.


https://github.com/user-attachments/assets/bc480704-d14d-42ac-a56c-af5a927e1730



***

The features of this simulator include the following:
* 6 degrees of freedom flat-Earth dynamics with quaternion or Euler angle attitude parameterizations. Capability to constrain certain degrees of freedom and correct for spherical or oblate Earth effects. 
* Open source and implemented in MATLAB. MATLAB was chosen as most control and estimation synthesis tools are written in MATLAB.
* Standalone toolbox to run simulations. Should be able to download and immediately hit run to start simulating. Two optional external toolboxes that can improve the capabilities include,
   * [`aircraft_3d_animation`](https://github.com/Ro3code/aircraft_3d_animation) is used for 3d attitude animations.
   * [Complete 1976 Standard Atmosphere](https://www.mathworks.com/matlabcentral/fileexchange/13635-complete-1976-standard-atmosphere) toolbox is used for high altitude simulations.
* Full control of the numerical integration algorithms. 4th order Runge-Kutta (default) as well as 2nd order Adams-Bashforth-Moulton are implemented for the integration scheme. Additionally, adaptive time stepping can be enabled.
* Access to the vehicle aerodynamics throughout the simulation. This is helpful for developing aircraft system identification models. Additionally, the aerodynamic model can be configured as analytical functions (fastest), lookup tables (for highest fidelity), or Newtonian aerodynamics for real-time hypersonic vehicle simulation.
* Simulation can be run on the command line or within a separate script. Which is desirable for running Monte Carlo simulations.
* Configurable environmental properties including steady wind, atmospheric boundary layer, continuous turbulence, WGS-84 gravity model.
* Vehicle and simulation is parameterized. Thus making it easy to run many simulations varying different parameters (center of gravity for instance).
* Sensor models that reflect real world sensor statistics.
* Control laws that can be completely customizable. Default are full-state PID or LQR control.
* Trim and linearization functions. These rely on MATLAB's nonlinear optimization functions including `fminsearch`.


***


The general architecture of the simulator is developed from the following books:
1. Phillips, _Mechanics of Flight_, Wiley, 2009.
2. Stevens, Lewis, Johnson, _Aircraft Control and Simulation: Dynamics, Controls Design, and Autonomous Systems: Dynamics, Controls Design, and Autonomous Systems_, Wiley, 2015.
3. Stengel, _Flight Dynamics_, Princeton University Press, 2022.



