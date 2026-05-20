# Network Security Incident Response - TCP SYN Flood DoS Attack

## Project Overview
This repository contains a professional Cybersecurity Incident Report detailing the detection, analysis, and architectural impact of a Layer 4 Denial of Service (DoS) attack. The investigation leverages protocol-level diagnostics to map out how exploitation disrupts baseline infrastructure.

## Objectives
* Identify and classify a single-source network-layer disruption.
* Document the technical mechanics of the TCP Three-Way Handshake (SYN, SYN-ACK, ACK).
* Analyze how a malicious traffic volume abuses the connection backlog buffer to cause server timeouts.
* Formulate clear documentation suitable for security leadership and technical teams.

## Key Findings
* **Attack Classification:** Denial of Service (DoS) via a TCP SYN Flood.
* **Mechanism:** The attacker inundated the server with connection-initiating SYN packets while withholding the final ACK responses, exhausting the host's finite memory allocation queues.
* **Impact:** Severe connection timeouts resulting in a complete denial of service for legitimate users attempting to access corporate web assets.

## Artifacts
* The complete, executive-ready analysis is available in the [Polished Incident Report PDF](./Cybersecurity_Incident_Report_DoS_Analysis.pdf).
