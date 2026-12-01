# Analog Switch Hardware Validation — Drive-by-Wire System

## Project Overview

Investigated the replacement of mechanical relays with SN3257 analog switches for a vehicle drive-by-wire system capable of selecting between manual vehicle signals and PS5 controller-based inputs.

My responsibilities included hardware validation, system schematic design, technical project planning, and translating client requirements into actionable engineering tasks.

## Engineering Objectives

- Evaluate analog signal-routing accuracy.
- Investigate switching behavior under simulated operating conditions.
- Identify potential hardware faults before system integration.
- Investigate power-loss behavior and manual takeover requirements.
- Develop an updated system schematic incorporating analog switches.

## Test System

| Component | Function |
|---|---|
| ESP32 | Switching control logic |
| SN3257 | Analog signal routing |
| Potentiometer | Simulated manual vehicle inputs |
| Periodic LED blinking | Simulated PS5 control activity |

## My Technical Contributions

- Designed hardware test schematics using Altium Designer.
- Developed a phased hardware validation methodology.
- Interpreted component datasheets and operating requirements.
- Conducted multi-channel voltage measurements.
- Investigated unexpected switching behavior and potential hardware faults.
- Designed the final system schematic incorporating SN3257 analog switches in place of mechanical relays.

## Project Management and Client Requirements

In addition to my technical responsibilities, I assumed project coordination and administrative responsibilities to ensure engineering activities aligned with client expectations.

- Translated client requirements into actionable engineering tasks.
- Established measurable task completion and acceptance criteria.
- Defined engineering deliverables based on client requirements.
- Contributed to project planning and task organization.
- Participated in Preliminary Design Reviews (PDRs) and Critical Design Reviews (CDRs).
- Supported the alignment of technical decisions with overall project objectives.

## Experimental Results

Representative bench measurements:

| Input Voltage | Output Voltage |
|---|---|
| 0.97 V | 0.98 V |
| 1.74 V | 1.75 V |
| 3.30 V | 3.30 V |

These measurements demonstrate close agreement between selected input and output voltages on a functioning test board.

Testing also identified unexpected near-zero output voltages on a separate board, requiring further hardware troubleshooting.

## Power-Loss Investigation

Investigating a supercapacitor-based power-loss mitigation solution proposed by a teammate to evaluate analog-switch behavior during supply interruptions.

## Future Work

- Integrate the actual PS5 controller into the test setup.
- Evaluate manual takeover behavior under representative operating conditions.
- Continue investigating power-loss mitigation.
- Progress the completed system schematic toward PCB implementation and system integration.

## Tools and Skills

**Technical:** Altium Designer, ESP32, analog circuit design, schematic development, datasheet interpretation, voltage measurements, hardware validation and troubleshooting.

**Project Management:** Requirements analysis, task decomposition, acceptance criteria development, engineering deliverables, client-oriented project planning, PDRs and CDRs.

## Project Scope

Testing was performed under simulated bench conditions. Successful vehicle integration and fail-safe manual takeover have not yet been established by these tests.
