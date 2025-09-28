# CODESYS Simulation of Factory

This project was developed as part of the **Sistemas e Automação** course.  
It models and implements a controller for automating a system of **box storage and palletizing**.  

The controller is modeled using **Grafcet** and implemented in **CODESYS** (IEC 61131-3 languages).  
The system operation is simulated in **Factory I/O**.

## Project Overview

The automated system performs the following tasks:

1. **Box Entry**  
   - Boxes enter the system through an entry cell with conveyors, emitters, and sensors.  
   - Two box types are supported: *medium* and *large*.  

2. **Automatic Storage (Warehouse)**  
   - Boxes placed on pallets are stored in an automated warehouse with 18 positions.  
   - A stacker crane moves pallets between input, storage, and output conveyors.  

3. **Palletizing Cell**  
   - A pick-and-place robot loads boxes onto shipping pallets.  
   - Medium pallets: up to 3 boxes (2 side by side, 1 on top).  
   - Large pallets: up to 2 boxes (side by side).  
   - Completed pallets are sent to the output conveyor for expedition.  

## System Control

- **Start/Stop Control**:  
  The system begins operation when the start button (*BSTART*) is pressed.  

- **Suspension**:  
  Temporarily halts part of the system (emitters, conveyors, and rotary table).  

- **Emergency Stop**:  
  Immediately stops palletizing, disables conveyors, and ensures system reset for safe operation.  

- **Counters and Indicators**:  
  - Track number of boxes stored by type.  
  - Track number of pallets shipped by type.  

## Project Files

- `TP3_CODESYS.project` → CODESYS controller implementation.  
- `TP3_V8.factoryio` → Factory I/O simulation scenario.  
- `Trabalho_pratico_3_GF_V4.pdf` → Official project description and specifications.  

## Requirements

- **CODESYS** (with IEC 61131-3 programming support)  
- **Factory I/O** (for simulation environment)  

## 🎯 Objectives

- Correctly implement the functional specifications of the system.  
- Ensure modular and structured control code.  
- Validate the system in simulation.  

## 👥 Authors

* Francisco Bessa Lopes Câmara

* Pedro Rafael Rocha Duarte

