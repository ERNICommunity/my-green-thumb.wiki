# Table of Contents <!-- omit in toc -->

- [1. Introduction and Goals](#1-introduction-and-goals)
  - [1.1. Vision](#11-vision)
  - [1.2. Goals](#12-goals)
- [2. Architecture Constraints](#2-architecture-constraints)
- [3. System Scope and Context](#3-system-scope-and-context)
- [4. Business Context](#4-business-context)
  - [4.1. Actors](#41-actors)
  - [4.2. Use Case Description](#42-use-case-description)
  - [4.3. Possible Activity Diagram for the Nursing Use-Case](#43-possible-activity-diagram-for-the-nursing-use-case)
  - [4.4. Requirements based on Use Cases](#44-requirements-based-on-use-cases)
- [5. Solution Strategy](#5-solution-strategy)
  - [5.1. Roadmap](#51-roadmap)
- [6. Building Block View](#6-building-block-view)
- [7. Approach for v0.1](#7-approach-for-v01)
  - [7.1. Hardware Requirements](#71-hardware-requirements)
  - [7.2. Hardware](#72-hardware)
  - [7.3. Prototype hardware v0.1](#73-prototype-hardware-v01)
- [8. Glossary](#8-glossary)

# 1. Introduction and Goals

## 1.1. Vision

Almost everybody has them at home, inside, outside, on the balcony or in the staircase. Sometimes they have a fulfilling life but most often they die a nasty death because their owner forgot to look after them. Plants.  
What if there’s a somebody over watching, give them the perfect nutrition without unnecessary wasting resources, maximizing the growth and their happiness?  
If you haven’t already one, MyGreenThumb will take care of your plants, pour them when needed, inform you, when something is going wrong.

## 1.2. Goals

MyGreenThumb should be a learning project for everyone interested. It should include at least an embedded device, an IoT service and a front end. Therefore, there are several different aspects which are or can be included like RE, embedded C/C++, IoT, DB management, UX, JavaScript/.., Unit Testing, CI/CD, Cyber Security. With these aspects the project could be part of different CoP like IoT, DevOps, Cyber Security, UX, perhaps even Data Science.

# 2. Architecture Constraints

The Microsoft cloud-computing-platform Azure must be used in this project.

# 3. System Scope and Context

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

# 4. Business Context

The System contains different Use Cases on the top level corresponding to several actors known form the System Scope and Context. The Azure IoT Service is represented by the Database actor and the Weather Service is an actor as well.

![Business Context Use Case](images/system-scope-context.png)

## 4.1. Actors

- Plant: The actual plant which the system is looking for
- User: The owner of the plant
- Admin: System administrator, has extended rights in compare to the User
- Database: Place where the systems stores its data. Is not part of the system
- Weather Service: Service which provides actual weather data

## 4.2. Use Case Description

### 4.2.1. Nursing

It is the business use case. The main target of the system should be the nursing of the plant. The Plant interacts bidirectional with this use case. To nurse a plant with the system a one-time *Setup* is required. Gathered data from the plant will be handed over to the *Database*. Data like configuration data can be read as well from the database. Weather data can be read from a *Weather Service* and used to improve the nursing behavior.

### 4.2.2. Plant Monitoring

The *User* can see the actual health state of the plant. The required data will be provided form the *Database*.  
Definition of "state"

### 4.2.3. Configure Nursing

The *User* can configure the nursing directly or he can load standard plant profiles. The changes in the plants configuration is stored in the *Database*.

### 4.2.4. Notify For Required Action

The system notifies the *User* about urgent issues which endangers the plant. Notifications are based on the data in the *Database*. The notification could be configurable as well.

### 4.2.5. Manage Users / Manage Plant Profiles

The *Admin* can add, modify or delete users or plant profiles stored on the *Database*.

## 4.3. Possible Activity Diagram for the Nursing Use-Case

![Activity diagram for the nursing use case](images/activity-diagram-nursing.png)

## 4.4. Requirements based on Use Cases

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

# 5. Solution Strategy

The Project should be released step by step in an agile manner. Beside the setup of the documentation platform, development process, repositories there should be these first product versions.

![Business-context versions](images/business-context.png)

## 5.1. Roadmap

![Approach for the v0.1 to v0.4](images/roadmap-v0.1-v0.4.png)

# 6. Building Block View

The building block view shows the static decomposition of the system into building blocks (modules, components, subsystems, classes, interfaces, packages, libraries, frameworks, layers, functions, operations, data structures, …) as well as their dependencies (relationships, associations).

![System Scope and Context](images/system-scope-context.png)

![System Scope and Context](images/system-scope-context-level-1.png)

![System Scope and Context](images/system-scope-context-level-2.png)

# 7. Approach for v0.1

![Approach for the v0.1 to v0.4](images/approach-v0.1-v0.4.png)

## 7.1. Hardware Requirements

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

## 7.2. Hardware

The following component diagram shows which components the hardware must contain.

![Hardware v0.1 component diagram](images/hardware-v0.1-component-diagram.png)

## 7.3. Prototype hardware v0.1

The prototype consists out of five parts. A controller board with a wifi module connected to a battery.  
A sensor to measure the soil moisture and an actor to control the water stream. A plastic bottle without bottom serves as water container.  
Perhaps an additional boost converter is needed to provide the voltage for the water valve relay.

![Visualization of how the hardware prototype v0.1 could look like](images/hardware-prototype-v0.1.png)

# 8. Glossary

| Term | Definition | Link |
| :--- | :--------- | :--- |
