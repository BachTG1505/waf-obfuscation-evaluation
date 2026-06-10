# WAF Evaluation Against Obfuscation Attacks

## Overview

This repository contains an undergraduate research project on evaluating the effectiveness of open-source Web Application Firewalls (WAFs) against obfuscated web attacks.

The study focuses on ModSecurity with OWASP Core Rule Set (CRS) 3.3.5 and evaluates how different obfuscation techniques affect WAF detection capability, bypass behavior, and false positive rate.

## Research Scope

- Web Application Firewall testing
- ModSecurity and OWASP CRS evaluation
- Obfuscated payload testing
- SQL Injection and XSS detection analysis
- Detection Rate and False Positive Rate evaluation
- WAF bypass behavior analysis

## Lab Environment

- Kali Linux
- Ubuntu Server 22.04
- Apache
- ModSecurity 2.9.7
- OWASP CRS 3.3.5
- DVWA
- Burp Suite
- GoTestWAF
- Docker

## Methodology

The experiment was conducted in an isolated virtual lab environment. DVWA was deployed as the vulnerable target application and protected by ModSecurity with OWASP CRS. Attack payloads were tested manually using Burp Suite and automatically using GoTestWAF.

The research measured WAF effectiveness using:

- Detection Rate
- False Positive Rate
- False Negative Rate
- Detection behavior across different Paranoia Levels

## Key Findings

- Obfuscation techniques can reduce WAF detection effectiveness.
- Higher OWASP CRS Paranoia Levels improve detection capability.
- Some encoding and transformation techniques may bypass default WAF configurations.
- WAF tuning is important to balance detection rate and false positives.

## Academic Report

The full academic report is included in this repository as a PDF file.

## Notes

This repository is intended for academic and defensive cybersecurity research purposes only.
All experiments were performed in an isolated lab environment.
