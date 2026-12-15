## 📌 DAY 02: EVOLUTION OF MODERN VEHICLES


From Mechanical Systems to Software-Defined Vehicles


Researcher: Odesanmi Olumide

Date: 15 December 2026

Research Field: Automotive Cybersecurity

Research Phase: Automotive Cybersecurity Fundamentals



# 1. Research Objectives


Today's research focuses on understanding how automobiles evolved from predominantly mechanical machines into sophisticated electronic and software-driven systems.


By the end of this session, the objectives are to:




Understand the evolution of automotive technology.


Explore the introduction of Electronic Control Units (ECUs).


Understand the development of in-vehicle communication networks.


Examine connected vehicles and software-defined vehicles.


Identify cybersecurity implications associated with this evolution.




# 2. Introduction


Modern vehicles are no longer just mechanical machines.


They increasingly operate as interconnected computing platforms containing embedded computers, sensors, electronic controllers, communication networks and software applications.


This transformation has improved vehicle performance, safety, comfort and connectivity.


However, it has also introduced cybersecurity challenges that require manufacturers and security professionals to protect vehicle systems against unauthorized access, manipulation and disruption.


# 3. Four Major Stages of Automotive Evolution


Stage 1: Traditional Mechanical Vehicles


Early vehicles relied heavily on mechanical and electromechanical components.


Examples include:




Mechanical steering systems.


Mechanical braking systems.


Carburettor-based fuel delivery.


Mechanical transmission systems.


Physical switches and gauges.




Cybersecurity perspective:


These vehicles had relatively limited digital connectivity. Their primary security concerns were mechanical reliability, physical access and safety rather than network-based cyberattacks.


Stage 2: Introduction of Automotive Electronics


As technology advanced, manufacturers began integrating electronic systems into vehicles.


Examples include:




Electronic fuel injection.


Engine Control Modules (ECMs).


Anti-lock Braking Systems (ABS).


Electronic airbag controllers.


Electronic ignition systems.




This introduced the Electronic Control Unit (ECU) as an important part of vehicle architecture.


Cybersecurity perspective:


Vehicle functions increasingly depended on embedded software and electronic controllers. Protecting these components became an important consideration.


Stage 3: Networked and Connected Vehicles


As the number of electronic components increased, vehicles required communication networks that allowed different ECUs to exchange information.


Examples of automotive communication technologies include:




CAN Bus.


LIN Bus.


FlexRay.


Automotive Ethernet.




Vehicles also incorporated technologies such as:




GPS navigation.


Bluetooth connectivity.


Wi-Fi.


Cellular communication.


Advanced infotainment systems.


Driver-assistance technologies.




Cybersecurity perspective:


Connectivity introduced additional interfaces that require protection.


For example, an infotainment system may communicate with external devices while other vehicle systems operate on internal networks.


Security professionals must consider how communication pathways are protected and whether systems are properly isolated.


Stage 4: Software-Defined Vehicles (SDVs)


A Software-Defined Vehicle is a vehicle in which software determines an increasing proportion of its functionality.


Modern vehicle architectures increasingly use powerful central computers, domain controllers and zonal controllers.


This enables:




Over-the-air (OTA) software updates.


Software-based feature improvements.


Advanced driver-assistance features.


Greater integration between vehicle systems.


More flexible software development.




Cybersecurity perspective:


Software-defined vehicles require strong software integrity protection, access control, secure communication, vulnerability management and secure update mechanisms.


Centralization can simplify some aspects of vehicle architecture, but it can also concentrate risk around important computing platforms.



# 4. Understanding Vehicle Architecture


📍A. Distributed Architecture


In a distributed architecture, several individual ECUs perform specific functions and communicate through vehicle networks.


Simplified illustration:


             VEHICLE NETWORK

    [Engine ECU]       [ABS ECU]
          \               /
           \             /
              [CAN Bus]
            /     |      \
           /      |       \
     [Airbag] [Body ECU] [TCM]



Each controller manages particular vehicle functions.


📍B. Centralized and Zonal Architecture


Newer vehicle designs increasingly combine centralized computing with zonal controllers.


Simplified illustration:


       [Central Computing Unit]
                  |
          [Vehicle Network]
                  |
       +----------+----------+
       |          |          |
    [Zone 1]   [Zone 2]   [Zone 3]
       |          |          |
    Sensors     Body      Powertrain
    and ECUs    Systems   Systems



Zonal controllers can manage components based on their physical location within the vehicle.


Important: These are simplified conceptual diagrams. Actual vehicle architectures vary between manufacturers and models. Distributed, domain and zonal designs can also coexist.


# 5. How Automotive Evolution Introduced Cybersecurity Risks




Technology
Cybersecurity consideration




Electronic Control Units
Embedded software protection


CAN Bus
Unauthorized or unexpected message transmission


Bluetooth
Unauthorized wireless connections


Wi-Fi
Network access risks


Cellular connectivity
Remote communication security


OTA updates
Software authenticity and integrity


Central computing
Access control and system isolation


Cloud-connected services
Backend infrastructure and data protection




An important distinction is that the presence of an interface does not automatically mean a vehicle has a vulnerability. Security assessments require evidence.


# 6. Practical Security Analyst Scenario


Imagine investigating a modern connected vehicle containing:




An infotainment system.


Bluetooth connectivity.


A telematics control unit.


Internal communication networks.


Central computing capabilities.




A cybersecurity analyst might investigate the following questions:




Which components communicate with external networks?


Which internal systems can those components access?


Are communication pathways properly segmented?


How are software updates authenticated?


Are security events monitored?


What happens if one component becomes compromised?




These are assessment questions, not claims that a particular vehicle is vulnerable.


# 7. Key Cybersecurity Lessons




Vehicle evolution has increased dependence on software and electronics.


ECUs are essential components of modern automotive architecture.


Communication networks allow different vehicle systems to exchange information.


Connectivity creates additional interfaces that require protection.


Software-defined vehicles introduce new software security and update-management responsibilities.


Automotive cybersecurity must consider both digital security and physical safety.




# 8. Day 02 Key Takeaways


The automobile has evolved significantly from a predominantly mechanical machine into a sophisticated electronic and software-driven platform.


This evolution has created opportunities for innovation but has also expanded the responsibilities of automotive cybersecurity professionals.


Understanding vehicle architecture is an important foundation for identifying attack surfaces, evaluating risks and recommending appropriate security controls.


# 9. Further Research Questions




How do Electronic Control Units communicate?


What is the architecture of a CAN Bus network?


What makes CAN Bus security challenging?


How do modern vehicles authenticate software updates?


How can manufacturers isolate critical vehicle systems?




# 10. References and Further Reading




International Energy Agency — Vehicle Software and Software-Defined Vehicles.


SAE International — Vehicle E/E Architecture and Key Technologies Enabling Software-Defined Vehicles.


IBM — Software-Defined Vehicles.


Intel — Architecture for Software-Defined Vehicles.




11. Next Research Session


DAY 03: Understanding Electronic Control Units (ECUs)


The next session will examine ECU functions, categories, communication methods and their importance in automotive cybersecurity.



# Researcher: Odesanmi Olumide


Educational research documentation. No real-world vehicle testing or vulnerability validation was performed during this session.


Research. Learn. Analyse. Document. Improve.


