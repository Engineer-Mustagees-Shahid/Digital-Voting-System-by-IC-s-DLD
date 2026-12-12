# LED Indicated Voting Machine Using Logic Gates and Counters

A Digital Logic Design (DLD) academic project developed at FAST-NUCES. The project demonstrates a two-candidate voting machine using digital logic integrated circuits, counters, decoders, a magnitude comparator, push buttons, seven-segment displays, and LEDs.

## Project Information

| Detail | Information |
|---|---|
| Institution | FAST-NUCES |
| Course | Digital Logic Design (DLD) |
| Project Title | LED Indicated Voting Machine Using Logic Gates and Counters |
| Supervisor | Prof. Muneeb Sohail |
| Section | SE-2B2 |

## Team Members

| Name | Registration Number |
|---|---|
| Muhammad Mustagees Shahid | 24P-3052 |
| Hunain Zahid | 24P-3085 |
| Mudassar Iqbal | 24P-3083 |

## Project Overview

The system is designed to register votes for two candidates using separate push buttons. Each button is connected to an intended vote-counting path.

The candidate vote totals are represented using 74LS90 decade counters and displayed through 74LS47 BCD-to-seven-segment decoder ICs.

A 74LS85 magnitude comparator compares the candidate counts. Its comparison outputs are intended to control LED indicators for leading-candidate and tie conditions.

## Main Features

- Two independent candidate voting inputs.
- Digital vote counting using 74LS90 counters.
- BCD-to-seven-segment conversion using 74LS47 ICs.
- Vote comparison using a 74LS85 magnitude comparator.
- Seven-segment vote count displays.
- LED-based winner/tie indication as proposed.

## Hardware Components

| Component | Quantity |
|---|---:|
| 74LS90 Decade Counter | 2 |
| 74LS47 BCD-to-Seven-Segment Decoder | 2 |
| 74LS85 Magnitude Comparator | 1 |
| Seven-Segment Displays | 2 |
| Push Buttons | 2 |
| LEDs | As required |
| Regulated 5V DC Supply | 1 |
| Resistors and Capacitors | As required |

## Working Principle

1. Candidate A and Candidate B are represented by separate push buttons.
2. Pressing a candidate's button is intended to increment that candidate's counter.
3. The counter produces a BCD output.
4. The 74LS47 decoder converts the BCD output into seven-segment display signals.
5. The 74LS85 compares the candidate count values.
6. Comparator outputs are intended to control the LED status indicators.

## Technologies and Tools

- NI Multisim
- Digital Logic Integrated Circuits
- 74LS-series TTL components
- Seven-Segment Displays
- Push Buttons and LEDs

## Repository Structure

```text
Digital-Voting-System-by-IC-s-DLD/
│
├── Project Multisim/
│   ├── Original Multisim design files (.ms14)
│   └── XML exports
│
├── Project Proposal/
│   ├── Project Proposal.pdf
│   └── Project Proposal.docx
│
├── Documentation/
│   └── Digital_Voting_System_Final_Report.pdf
│
└── README.md
```

## Documentation

The final project report contains:

- Project introduction and objectives
- Hardware component descriptions
- System architecture
- Circuit working principle
- Multisim project-file analysis
- Design considerations and limitations
- Testing and verification plan
- Conclusion and references

**Final Report:** `Documentation/Digital_Voting_System_Final_Report.pdf`

## Design Limitations

- The proposed design supports two candidates.
- A single 74LS90 counter stage normally represents one decimal digit (0–9).
- Higher vote counts require additional counter stages and cascading.
- Push-button debouncing may be required for reliable counting.
- The 74LS85 comparator has a four-bit comparison width.
- The project does not implement voter authentication, ballot secrecy, or secure election storage.

This project is intended for academic learning and digital logic demonstration, not real-world election deployment.

## Project Status

The repository includes the project proposal and Multisim design exports. The final circuit's complete pin-level correctness and all operating conditions should be verified through Multisim simulation before claiming full functional validation.

## License

This repository is maintained as an academic university project.
