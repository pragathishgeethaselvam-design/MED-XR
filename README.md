# MED-XR - Interactive AR/VR Medical Learning and Clinical Simulation Platform

## Problem Statement

Traditional medical education primarily depends on textbooks, lectures, videos, and 2D anatomical diagrams. These methods provide limited opportunities for students to explore complex human anatomy in three dimensions and experience interactive virtual medical learning environments. Access to practical simulation facilities can also be limited due to equipment costs and availability. Students need an integrated and engaging learning platform that supports interactive anatomy visualization, repeatable educational simulations, physical interaction, and structured learning progress tracking.

## Description

MED-XR is an integrated medical education platform that combines Augmented Reality (AR), Virtual Reality (VR), and an ESP32-based physical hardware controller to provide an interactive and immersive learning experience.

The AR module enables students to explore interactive 3D anatomical models, starting with the human heart, through smartphone-based marker recognition. Students can select anatomical structures, view relevant information, and participate in interactive quizzes.

The VR module uses the Meta Quest 3 headset to provide virtual medical learning environments, virtual patient interaction, and guided educational simulation scenarios.

The hardware module consists of an ESP32-based controller equipped with a joystick, push buttons, and an OLED display. It communicates wirelessly with the Unity application to support navigation, quiz interaction, and gamified learning activities.

All three modules are designed to integrate into a unified MED-XR application using Unity, with features such as points, levels, scores, feedback, and student progress tracking.

MED-XR aims to make medical education more interactive, engaging, and accessible through immersive technologies.

## Key Features

- **AR-Based 3D Anatomy Learning:** Explore interactive 3D anatomical models using a smartphone camera and AR marker recognition.
- **Interactive Human Heart Model:** View and select anatomical structures to understand their functions and related information.
- **VR Medical Learning Environment:** Experience virtual medical environments and educational scenarios using Meta Quest 3.
- **Virtual Patient Interaction:** Interact with virtual patients through guided educational simulation activities.
- **ESP32 Physical Controller:** Use a joystick, push buttons, and OLED display for physical navigation and quiz interaction.
- **Wireless Hardware Communication:** Connect the ESP32 controller with the Unity application through Wi-Fi or Bluetooth.
- **Gamified Learning System:** Implement points, levels, quizzes, scores, and student progress tracking.
- **Integrated Learning Dashboard:** Bring AR, VR, controller interactions, and learning assessments together in one platform.

## Technologies Used

- **Programming Languages:** C#, C/C++
- **Application Development:** Unity
- **Augmented Reality:** AR Foundation
- **Virtual Reality Integration:** OpenXR
- **VR Interaction:** XR Interaction Toolkit
- **3D Modelling:** Blender
- **Hardware Platform:** ESP32
- **Hardware Communication:** Wi-Fi / Bluetooth
- **Database:** Firebase or a suitable database for student progress and scores

## Tools Used

- Unity Editor – Application and AR/VR development
- Visual Studio / Visual Studio Code – Code development
- Arduino IDE – ESP32 controller programming
- Blender – 3D anatomical model creation
- Git – Version control
- GitHub – Source code management and project collaboration

## Team Members

| Name | Roll Number | Role |
|---|---|---|
| RUDRESH AN | 7376251CS373 | AR Anatomy Learning |
| S PRANESH | 7376252AD299 | AR Anatomy Learning |
| PRAGATHISH P | 7376252IT277 | VR Medical Simulation |
| ANAKA AS | 7376252IT277 | VR Medical Simulation |
| PRANESH M | 7376252AD274 | Hardware Controller and Gamification |
| DIVYA K | 7376252IT153 | Hardware Controller and Gamification |

## How to Run

To be added.

Setup instructions will be updated after the AR, VR, and ESP32 modules are developed and integrated.

---

**Note:** MED-XR is an educational simulation platform. It does not replace supervised clinical training or authorize users to perform medical procedures.
