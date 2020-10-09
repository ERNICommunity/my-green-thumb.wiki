# Table of Contents <!-- omit in toc -->

- [1. Introduction and Goals](#1-introduction-and-goals)
  - [1.1. Vision](#11-vision)
  - [1.2. Goals](#12-goals)
- [2. Stakeholders](#2-stakeholders)
- [3. Architecture Constraints](#3-architecture-constraints)
- [4. System Scope and Context](#4-system-scope-and-context)
- [5. Business Context](#5-business-context)
  - [5.1. Actors](#51-actors)
  - [5.2. Use Case Description](#52-use-case-description)
  - [5.3. Possible Activity Diagram for the Nursing Use-Case](#53-possible-activity-diagram-for-the-nursing-use-case)
  - [5.4. Requirements based on Use Cases](#54-requirements-based-on-use-cases)
- [6. Solution Strategy](#6-solution-strategy)
  - [6.1. Roadmap](#61-roadmap)
- [7. Building Block View](#7-building-block-view)
- [8. Approach for v0.1](#8-approach-for-v01)
  - [8.1. Tasks](#81-tasks)
  - [8.2. Hardware Requirements](#82-hardware-requirements)
  - [8.3. Hardware](#83-hardware)
  - [8.4. Prototype hardware v0.1](#84-prototype-hardware-v01)
- [9. Glossary](#9-glossary)

# 1. Introduction and Goals

## 1.1. Vision

Almost everybody has them at home, inside, outside, on the balcony or in the staircase. Sometimes they have a fulfilling life but most often they die a nasty death because their owner forgot to look after them. Plants.
What if there’s a somebody over watching, give them the perfect nutrition without unnecessary wasting resources, maximizing the growth and their happiness? If you haven’t already one, MyGreenThumb will take care of your plants, pour them when needed, inform you, when something is going wrong.

## 1.2. Goals

MyGreenThumb should be a learning project for everyone interested. It should include at least an embedded device, an IoT service and a front end. Therefore, there are several different aspects which are or can be included like RE, embedded C/C++, IoT, DB management, UX, JavaScript/.., Unit Testing, CI/CD, Cyber Security. With these aspects the project could be part of different CoP like IoT, DevOps, Cyber Security, UX, perhaps even Data Science.

# 2. Stakeholders

| Name          | Role               | Expectations           |
| :------------ | :----------------- | :--------------------- |
| Product Owner | Rey Philipp        |                        |
| Developer     | Freudiger Raphael  | Focus: SW-Architecture |
| Developer     | Niklaus Dieter     | Focus: HW-Development  |
| Developer     | Stanley Ho Tak Lam | Focus: RE-Engineering  |
| Developer     | Frutiger Daniel    |                        |
| Expert        | Vaquero Oscar      | Azure IoT              |

# 3. Architecture Constraints

ERNI has chosen and licensed the Microsoft cloud-computing-platform Azure for further development projects. Therefore, Azure IoT must be used in this project.

# 4. System Scope and Context

The System interacts with several actors and other Systems/Services. It must provide an interface to each of them.

![System Scope and Context](images/system-scope-context.png)

The following table gives a general overview of the systems needed interfaces.

| From              | To                | Description                                                                    |
| :---------------- | :---------------- | :----------------------------------------------------------------------------- |
| Plant             | MyGreenThumb      | The System must be able to drain the plant.                                    |
| MyGreenThumb      | Plant             | The System must be able to measure the soil moisture                           |
| User              | MyGreenThumb      | The System must provide a GUI for interactions with the User                   |
| MyGreenThumb      | User              |
| MyGreenThumb      | Azure IoT Service | The System must be able store data in the Azure cloud.                         |
| Azure IoT Service | MyGreenThumb      | The System must be able to read and to get notifications from the Azure cloud. |
| Weather Service   | MyGreenThumb      | The System can receive weather data from a service.                            |

# 5. Business Context

The System contains different Use Cases on the top level corresponding to several actors known form the System Scope and Context. The Azure IoT Service is represented by the Database actor and the Weather Service is an actor as well.

![Business Context Use Case](images/system-scope-context.png)

## 5.1. Actors

- Plant: The actual plant which the system is looking for
- User: The owner of the plant
- Admin: System administrator, has extended rights in compare to the User
- Database: Place where the systems stores its data. Is not part of the system
- Weather Service: Service which provides actual weather data

## 5.2. Use Case Description

### 5.2.1. Nursing

It is the business use case. The main target of the system should be the nursing of the plant. The Plant interacts bidirectional with this use case. To nurse a plant with the system a one-time *Setup* is required. Gathered data from the plant will be handed over to the *Database*. Data like configuration data can be read as well from the database. Weather data can be read from a *Weather Service* and used to improve the nursing behavior.

### 5.2.2. Plant Monitoring

The *User* can see the actual health state of the plant. The required data will be provided form the *Database*.  
Definition of "state"

### 5.2.3. Configure Nursing

The *User* can configure the nursing directly or he can load standard plant profiles. The changes in the plants configuration is stored in the *Database*.

### 5.2.4. Notify For Required Action

The system notifies the *User* about urgent issues which endangers the plant. Notifications are based on the data in the *Database*. The notification could be configurable as well.

### 5.2.5. Manage Users / Manage Plant Profiles

The *Admin* can add, modify or delete users or plant profiles stored on the *Database*.

## 5.3. Possible Activity Diagram for the Nursing Use-Case

![Activity diagram for the nursing use case](images/activity-diagram-nursing.png)

## 5.4. Requirements based on Use Cases

| Use Case                                    | Req ID   | Description                                                                                          | Version |
| :------------------------------------------ | :------- | :--------------------------------------------------------------------------------------------------- | :------ |
| 5.2.1. Nursing                              | 5.2.1.R1 | The System must be set up for initial operation                                                      |         |
|                                             | 5.2.1.R2 | The System must be able to water the plant when the soil moisture is falling under a certain level.  |         |
|                                             | 5.2.1.R3 | The System must be able to add nutrients to the plant                                                |         |
|                                             | 5.2.1.R4 | The System must be able to start and stop the watering process                                       |         |
|                                             | 5.2.1.R5 | The System must be able to skip a watering point in time when the soil is too moist                  |         |
|                                             |          |                                                                                                      |         |
| 5.2.2. Plant Monitoring                     | 5.2.2.R1 | The System must be able to monitor incidence of light                                                |         |
|                                             | 5.2.2.R2 | The System must be able to monitor the health of the plant (insect infestation, spoiled leaves etc.) |         |
|                                             | 5.2.2.R3 | The System must be able to monitor the room temperature                                              |         |
|                                             | 5.2.2.R4 | The System must be able to monitor soil moisture                                                     |         |
|                                             | 5.2.2.R5 | The System must be able to differentiate between night and day time                                  |         |
|                                             |          |                                                                                                      |         |
| 5.2.3. Configure Nursing                    | 5.2.3.R1 | The System must provide a GUI for interactions with the User                                         |         |
|                                             | 5.2.3.R2 | The User can configure a manual intervall to water the plant                                         |         |
|                                             | 5.2.3.R3 | The user can manually configure the amount of water given to the plant                               |         |
|                                             | 5.2.3.R4 | The user can configure one or multiple fixed times to water the plant                                |         |
|                                             |          |                                                                                                      |         |
| 5.2.4. Notify For Required Action           | 5.2.4.R1 | The System can receive weather data from a service.                                                  |         |
|                                             | 5.2.4.R2 | The System must be able to read and to get notifications from the Azure cloud.                       |         |
|                                             | 5.2.4.R3 | The system must be able to perceive plant information from a database                                |         |
|                                             | 5.2.4.R4 | The System must be able to notify when the water tank is bellow a certain level                      |         |
|                                             |          |                                                                                                      |         |
| 5.2.5. Manage Users / Manage Plant Profiles | 5.2.5.R1 | The System must be able store data in the Azure cloud.                                               |         |
|                                             | 5.2.5.R2 | The System must be able to manage multiple users (up to XX)                                          |         |
|                                             | 5.2.5.R3 | The System must be able to manage multiple plant profiles (up to XX)                                 |         |
|                                             | 5.2.5.R4 | The System has an "Admin" user with add, edit and delete privileges                                  |         |
|                                             |          |                                                                                                      |         |
|                                             |          |                                                                                                      |         |
|                                             |          |                                                                                                      |         |


# 6. Solution Strategy

The Project should be released step by step in an agile manner. Beside the setup of the documentation platform, development process, repositories there should be these first product versions.

![Business-context versions](images/business-context.png)

## 6.1. Roadmap

![Approach for the v0.1 to v0.4](images/roadmap-v0.1-v0.4.png)

# 7. Building Block View

The building block view shows the static decomposition of the system into building blocks (modules, components, subsystems, classes, interfaces, packages, libraries, frameworks, layers, functions, operations, data structures, …) as well as their dependencies (relationships, associations).

![System Scope and Context](images/system-scope-context.png)

![System Scope and Context](images/system-scope-context-level-1.png)

![System Scope and Context](images/system-scope-context-level-2.png) 

# 8. Approach for v0.1

![Approach for the v0.1 to v0.4](images/approach-v0.1-v0.4.png)

## 8.1. Tasks

| Name                                                   | Description                                                                                                                                                                                                                          | Time/PD | Role               |
| :----------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------ | :----------------- |
| Project Planning                                       | Create a general milestone-plan for the hole project and the detail plan for the v0.1 with a list with all tasks                                                                                                                     | 0.5     | PO, Developer      |
| Get Azure IoT Knowhow                                  | Build up Azure IoT know-how to answer the following questions: What are the requirements for an embedded device to establish a connection to Azure / How is Azure IoT working / What is the knowledge of ERNI in this sector (Oscar) | 1.0     | Developer          |
| Hardware Requirements                                  | Define hardware requirements for the version v0.1                                                                                                                                                                                    | 0.5     | Developer          |
| Hardware Evaluation                                    | Evaluate hardware based on the HW-requirements                                                                                                                                                                                       | 1.0     | Developer          |
| Hardware Clarification and Choice                      | Based on Hardware requirements and in consultation with Didi                                                                                                                                                                         | 0.5     | 2x Developer       |
| Hardware Assembly and Test                             | Connect several components and test uC-board with a hello-world program                                                                                                                                                              | 2.0     | Developer          |
| Toolchain Choice and Setup                             | Choose the development tools according to the uC Board and Azure                                                                                                                                                                     | 3.0     | Developer          |
| Elicitation of Top-Level Requirements                  | Elicit and document functional and non-functional requirements                                                                                                                                                                       | 1.5     | Developer          |
| Validation and Consolidation of Top-Level Requirements | Validate and consolidate requirements with a walkthrough                                                                                                                                                                             | 0.75    | 1-2x Developer, PO |
| Setup Documentation Platform and Guidelines            | Choose a documentation platform. Create a guideline for the documentation. Transfer this document to the platform.                                                                                                                   | 1       | Developer          |
| SW-Architecture                                        | Refine/define architecture with SW-Architects                                                                                                                                                                                        | 1       | 2x Developer       |
| Implementation                                         | Status LEDs / Get soil moisture sensor data / Switch valve on and off / Regulator / Config-Management                                                                                                                                | 3.0     | Developer          |
| Sum of Person Days:                                    |                                                                                                                                                                                                                                      | 15.75   |

## 8.2. Hardware Requirements

| Name                              | Description                                                           |
| :-------------------------------- | :-------------------------------------------------------------------- |
| Interface to Azure IoT            | Must have a Wifi                                                      |
| Interface to soil moisture sensor | Must have an SPI/I2C interface for the communication with the sensor  |
| Interface to valve                | Must have an output (GPIO) to control a water valve                   |
| Independence                      | Must be able to get its current form a battery                        |
| Low-Energy                        | The power consumptions of the components should be as low as possible |
| Form-Factor                       | The hardware should be as small as possible                           |
| SW-Support                        | The uController platform must have a supported libs                   |
| Community                         | The chosen platform should have an active community                   |
| Debugging                         | The platform must be debug-able                                       |
| PlatformIO                        | The chosen platform must be supported by PlatformIO                   |
| freeRTOS                          | The platform must be able to run a freeRTOS                           |

## 8.3. Hardware

The following component diagram shows which components the hardware must contain.

![Hardware v0.1 component diagram](images/hardware-v0.1-component-diagram.png)

## 8.4. Prototype hardware v0.1

The prototype consists out of five parts. A controller board with a wifi module connected to a battery. 
A sensor to measure the soil moisture and an actor to control the water stream. A plastic bottle without bottom serves as water container.
Perhaps an additional boost converter is needed to provide the voltage for the water valve relay.

![Visualization of how the hardware prototype v0.1 could look like](images/hardware-prototype-v0.1.png)

### 8.4.1. Soil moisture Sensor

There are two types of soil moisture sensors in the low cost sector, a resistive and a capacitive. One measures the electrical conductivity of the soil and the other the change in capacitance that’s associated with dielectric permittivity.
The capacitive sensors have one big advantage. The probe for measuring a magnetic field don’t need direct contact to the soil like the resistive probe and is therefore corrosion-free.

With other, more expensive and better technologies for measuring the soil moisture: Standing wave, and Time Domain Reflectometry (TDR) measure the dielectric constant of the soil whereas the neutron probe measures the hydrogen content of soils.

Requirements: Durability, Power Supply 3.3V/5V, Measurement accuracy,

Infos: https://www.ictinternational.com/casestudies/which-soil-moisture-sensor-should-i-choose-2/

### 8.4.2. Water Valve

Requirements: Durability, Power Supply 3.3V/5V, Form-facture, Normally-Closed

# 9. Glossary

| Term | Definition | Link |
| :--- | :--------- | :--- |
