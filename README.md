# Evaluating the Efficacy of Zero-Trust Network Architecture (ZTNA) in Containing Ransomware Lateral Movement

**A Quantitative Validation of the NIST SP 800-207 Standard against Ransomware Propagation**

**Author:** Precious Ebuka Okeke  
**Student ID:** 2311134  
**Module:** HCS 512 Final Project  
**Institution:** School of Design and Informatics, Abertay University, Dundee, UK  
**Year:** 2025/26

## Abstract

This master's dissertation quantitatively evaluates the effectiveness of a NIST SP 800-207 compliant Zero-Trust Network Architecture (ZTNA) in containing ransomware lateral movement compared to a traditional flat perimeter network.

Using an air-gapped Oracle VirtualBox testbed with pfSense as the Policy Enforcement Point (PEP), Kali Linux as the attacker, and Windows 10 as the victim, the study ran 20 automated attack iterations per topology. A custom Python orchestrator script simulated reconnaissance (nmap), SMBv2 credential brute-force (Hydra), and benign payload delivery (smbclient).

### Key Results
- **Topology A (Flat Network):** 0% Block Rate, mean Time-to-Compromise (TtC) of **1.39 seconds**.
- **Topology B (Micro-segmented ZTNA):** **100% Block Rate**, mean termination time of approximately **2.20 seconds**.
- Controlled breach (explicit policy exception) confirmed containment of blast radius.

The results provide empirical, forensic timing data supporting ZTNA adoption for limiting lateral movement in the Cyber Kill Chain.

## Repository Contents
- `2311134_HCS512_Dissertation.pdf` — Full dissertation (PDF)
- Polished Word versions of the dissertation
- `scripts/` — Python orchestration scripts used for Topology A and Topology B
- Raw experimental data tables (included in the dissertation)

## Keywords
Zero-Trust Network Architecture, NIST SP 800-207, Ransomware Lateral Movement, Time-to-Compromise, Micro-segmentation, Cyber Kill Chain, Policy Enforcement Point (PEP)

## Citation
Okeke, P. E. (2025/26). *Evaluating the Efficacy of Zero-Trust Network Architecture (ZTNA) in Containing Ransomware Lateral Movement*. Master's dissertation, Abertay University.

---
*This repository hosts the academic work for transparency and reproducibility in cybersecurity research.*