# Group E - A solution for simulation lifecycle management

This wiki is the main source of documentation for the users and developers of the software.

## Project Description
In many domains of application, Modeling and Simulation (M&S) has shown to be useful to study real-world systems and to support decision-making through models that abstract the systems under study. M&S requires fewer resources and involves less risk than studying the system itself. It is a way to evaluate new or upgraded systems without compromising limited resources, interrupting operations, compromising safety, etc. However, building accurate models that adequately represent real-world systems is a difficult and time-consuming task that requires extensive domain knowledge and a deep understanding of the simulation method used. Because of the significant effort involved in understanding a specific domain and building the required models, the tendency in the field is to build single-use simulators.

Generic simulation methods, such as the Discrete Event System Specification (DEVS), are well-positioned to break down the disciplinary silos. DEVS supports hierarchical and modular model development, it favors reusability for models. It is based on a rigorous formalism to manage inputs and outputs of atomic models, the basic block of the specification. Atomic models can be integrated into larger, more complex coupled models. Regardless, because of its lack of approachability, the DEVS specification sees only limited usage in the industry and outside the research community. Compounding the issue is the fact that DEVS approachability rarely is the subject of research by the community. Thus, the available development environment, particularly for non-expert users, does not adequately support modeling, experiment management, or building DEVS based applications.

Over the past decade of conferences in the field of modeling and simulation, panels of eminent researchers have identified several grand challenges that should guide research by the community. Notably, two of these challenges are related to the approachability of the discipline by non-expert users:

1. Fujimoto identifies the need to lessen the burden on the modelers by reducing the efforts required to develop models [1]. It should be possible to compose existing models of subsystems into an accurate model of a wider system.
2. Taylor et al. identify the democratization of M&S as a challenge to be addressed [2]. Researchers now require adequate tools that will support them in building online platforms, mobile applications, developing customized robot behaviors, planning the use of space, etc. These tools empower researchers in fields other than M&S to collaborate across multiple application domains.

In this project, we propose to implement a workflow-based approach for complete simulation lifecycle management. Through this system, users will be able to submit geospatial data, convert them into spatial DEVS simulation models, and execute the simulation using the Cadmium simulator developed at the Advanced Real-Time Simulation Laboratory. Simulation results will then be optimized for web visualization in the DEVS WebViewer developed in the same laboratory.

## References
[1] R. M. Fujimoto, "Research challenges in parallel and distributed simulation," ACM Transactions on Modeling and Computer Simulation (TOMACS), vol. 26, no. 4, p. 29, 2016. 

[2] S. J. Taylor, A. Khan, L. K. Morse, A. Tolk, L. Yilmaz, J. Zander, and P. J. Mosterman, "Grand challenges for modeling and simulation: simulation everywhere — from cyberinfrastructure to clouds to citizens," Simulation: Transactions of the Society for Modeling and Simulation International, vol. 91, no. 7, pp. 648-665, 2015.



## ReadMe

* [readme](https://github.com/romancardenas/Group_E_Simulation_Lifecycle/blob/main/README.md)

##  Documentation

* [[Developer Documentation]]

* [[User Documentation]]