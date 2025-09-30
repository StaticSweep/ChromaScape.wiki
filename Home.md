## Welcome to the ChromaScape wiki!

ChromaScape is a **low-level, color-based automation suite for OSRS**, designed for flexibility, precision, and educational use. It provides a modular architecture for building custom automation scripts using virtual input, computer vision, and screen-based interaction.

This project prioritizes code clarity, customizability, and full user control - offering an alternative to bloated or closed-source clients. It also serves as a practical way to learn and apply essential programming principles such as object-oriented design, dependency injection, the single responsibility principle, and more.

---

## Core Documentation
- [Pre-requisite installations](Pre‐requisite-installations)  
  A ground-up tutorial on what to install and why!

- [Making Your First Script](./Making-your-first-script)  
  A beginner-friendly walkthrough of creating and running your first automation script.

- [Requirements](./Requirements)    
  General requirements for configuring RuneLite to work with this project.

- [Colour Picker](./Colour-picker)  
  How to take a screenshot, define HSV ranges, and create reusable colour profiles.

- [ZoneManager & SubZoneMapper](./ZoneManager-&-SubZoneMapper)  
  Explanation of how screen regions are mapped and the quirks of Zones.

- [Contributing Guidelines](./Contributing-guidelines)  
  Code style, structure, licensing, and how to get involved in improving ChromaScape.

---

# Project Architecture

ChromaScape is split into clean modular layers:

- `controller`: Manages stateful core utilities and safely dispatches them.
- `base`: Abstract base for all user scripts.
- `utils.core`: Single-purpose utilities like VirtualMouseUtils, TemplateMatching, etc.
- `utils.domain`: Feature-level abstractions like ZoneManager, based on multiple core utilities.
- `utils.actions`: Reusable code snippets useful in any script.
- `web`: Hosts the local UI and handles script serving + the colour picker.
- `scripts`: This is where you keep your scripts.
- `api`: API connections such as DAX for the walker.

## Diagram

<img width="100%" height="100%" alt="ChromaScape" src="https://github.com/user-attachments/assets/4da7550d-b38e-48e6-8b27-72e9f43c9a14" />

