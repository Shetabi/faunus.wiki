# Faunus Software MVP

# Introduction
Maintaining a houseplant is one of the daily routines in today's world. According to [Data Bridge Market Research](https://www.databridgemarketresearch.com/reports/global-indoor-plants-market), the home plant maintenance market is growing every year, and in 2022, the volume of the plant maintenance market is expected to reach 26 billion dollars. According to [Terrarium Tribe](https://terrariumtribe.com/houseplant-statistics/) research, yellowing or browning of plant leaves is the main concern for houseplant keepers. One of the reasons for the yellowing of plant leaves is insufficient watering, which can be attributed to plant and environmental conditions.


# Definitions and Terms
_**Plant maintenance:**_ any activity that improves the quality of plant, like flower and `...`, life. As:
* Watering (litter)
* Greed (Month Range)
* Lighting (Sun, Shade, Part Sun)
* Determining the maintenance environment (inside or outside)
* Determining the climate of the maintenance area (Humid (Dry, Wet, Semiwet) weather - (Cold, Warm, Semi Cold, Semi Warm )
* Planning and settings of environment, climate and Fertilizing. (Fertilizing: Low, Medium, High Dose)
* Etc`...`

# Project Scope
The purpose of the system is to help Plant keepers for continuous maintenance of house plants.

# Proof Of Concept(POC)
The purpose of the POC step is to implement a basic system so that with the help of feedback received from one or more selected users, we can measure whether Faunus has been successful in helping to maintain the plant or not.
Since the reasons for the yellowing of the leaves of the house plant are very diverse and it takes time to build a system that includes all the problems of plant maintenance. The purpose of the proof-of-concept step is to solve problems related to watering.

# POC Scope
In the POC Phase, since the focus is on solving users' problems in the field of plant watering, the requirements of this step are as follows:
## Default Maintenance settings:
* The storage environment is a closed space
* Sunlight
* The selected plant is the default in the system.
* The watering program is the default.

## Functional Requirements:
* As a _**plant irrigator**_, I want to be reminded of the watering time so that I don't need to remember or write down the watering time to water the plant.
* As a _**plant irrigator**_, I want to know how much water a plant needs so that I don't need to search or maintain the amount of water needed by each plant.
* As a _**plant irrigator**_, I want to see the name and image of the plant to ensure that the plant information matches the plant itself.
* As a _**plant irrigator**_, I want to be reminded again not to forget the watering time until I have recorded the watering action.
* As a _**plant irrigator**_, I want to record the irrigation action so that there is no disruption in the irrigation order.

## Non Functional Requirements:
* _**Simplicity:**_ Recording of irrigation should be simple to ensure that the user always records irrigation.


## Success Criteria:
As it mentioned. There are many reasons for yellowing leaves, and improper watering is only one of those reasons. For this reason, to prove that the system has been successful in helping to maintain and irrigate the plant, it can be concluded by recording the time of watering the plant by the user and checking its compatibility with the plant's environment, whether the user has done the watering regularly or not.
In addition to recording the irrigation time, it is possible to evaluate the proof of concept Phase by interviewing before and after using the system and checking its results.

# Implementation Considerations:
## POC Phase:
* The front end will be with React
* The backend will be done with Java services
* Mock service facilities may be used for production time
* A lightweight database will be selected, such as SQLite or similar
* In this phase, the correct functioning of the system is considered, and the optimal functioning and performance, aesthetic aspect, security, ease of use, flexibility, reusability, comprehensibility and the way of exchanging information will have a simple form. However, the minimum required of these attributes will be considered.
* The business plan will be prepared after the initial phases.
* The project is faced with economic and technological limitations in the early stages of implementation, but these limitations will also be discussed in the next phases when preparing the business plan.

## POC Requirements:
* To help plant watering, users need:
* View the information of the plant they keep (photo, scientific name, common name, best storage conditions and watering time)
* The user can record the watering of the plant in the system as well in response to the notification
* The system will remind the user of the watering schedule.
* If the user recorded his irrigation and the irrigation was not at the appropriate time. The system automatically calculates the next watering time and reminds you of the next watering at the right time.
* The information should be kept in such a way that the regularity of irrigation by the user can be calculated and displayed at any time.

# Requirements Brainstorming
_**Faunus System Requirements:**_
* The possibility of adding a location by irrigator to check the weather conditions
* The possibility of adding different types of plants in the form of tags to determine the maintenance strategy
* Ability to choose plant storage space (closed space, open space) to suggest choosing plant from the list
* Adding the type of plant storage location by the florist, such as office, living room, bedroom, etc., to suggest choosing plants from the list
* Choosing the amount of light radiation in the selected place of storage
* Determining the amount of time to handle plants in order to check the maintenance strategy
* The possibility of sending reminders about important points in different situations
* The ability to select a plant from the list of available plants in the list of available plants to add to my plant by the florist
* The possibility of adding new plants to the list of available plants in the bank and the list of my plants
* Adding a maintenance program including sunbathing, watering, humidification, etc. by irrigator
* The possibility of adding the bulk feeding service of plant information from the sources identified by the system editors.
* The possibility of adding plant maintenance characteristics such as the difficulty or ease of moisture absorption, light absorption, toxic or non-toxicity, water absorption, suitable temperature in different seasons of the year and weather conditions, and the difficulty of maintaining plant beds, plant beds (pots, gardens), Type of soil, type of fertilizer and other additives and etc.
* Adding the list of possible diseases for specific species or plants by the editor with irrigator
* A new disease report by a irrigator or editor for a specific species or plant
* Adding treatment prescriptions for different diseases according to the species of plants or specific plants
* It is possible to insert a comment or personal experience by the editor or irrigator on a particular species or plant and the possibility of sharing with other irrigator or editors.


# External Links:
User Interface Design: [This](https://www.figma.com/file/3EhqnMoIqyRpqWAo6PTOt8/Faunus?type=design&node-id=0%3A1&mode=design&t=vBCtTkV2IkX2cEMr-1)

App Implementation: [This](https://github.com/Shetabi/faunus).
***
