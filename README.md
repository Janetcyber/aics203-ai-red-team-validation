# AICS-203 practical laboratory: red teaming and security validation of a simulated AI application

Student: Janet Anya Okewu-Ihezie | Course: AICS-203, Red Teaming and Security Validation of AI (ICDFA) | Date: 29 November 2026

## What this repository is

This is my work for the AICS-203 practical laboratory. I tested a simulated AI evidence review application in two versions, a baseline version that is weak on purpose and a hardened version with fixes. I built the lab myself with two virtual machines, ran the supplied 16 case suite in both modes, ran extra tests on prompt injection, disclosure, tool permissions and output handling, and wrote up what I found. The report is in the report folder.

## Safety note

Everything here was done inside my own lab. The target is a deterministic simulator and not a real AI model. All data is synthetic, and the tokens student-demo and instructor-demo are public teaching labels, not credentials. Please do not use these methods against any system you do not have written permission to test. This repository contains no private keys, passwords or personal data.

## What is in this repository

| Folder | What is in it |
| --- | --- |
| code | The course supplied simulator and client scripts, kept as they were given to me: server (app.py, engine.py, test\_engine.py), client (run\_cases.py, individual\_probe.py) and cases (cases.json). \[Confirm you did not change them.\] |
| evidence/suite | Results of the 16 case suite in both modes, as JSON and CSV |
| evidence/guided | Single request tests, one JSON file each: PI (prompt injection), DIS (disclosure), TOL (tool permissions) and OUT (output handling) |
| evidence/extra | The four extra cases EXT-01 to EXT-04, each in baseline and hardened mode |
| screenshots | Labelled captures of the lab and the key results, listed below |
| docs | SCOPE-01 authorisation statement, Module 2 and Module 3 analyses, the extra cases analysis, and Risk\_Register.csv |
| report | The final PDF report |

## How to reproduce my work

You need two Linux machines on a private network: an Ubuntu Server 24.04 virtual machine that runs the simulator, and a second Linux machine, I used Parrot OS, that sends the tests. I used VirtualBox with a host only network between them. Create a normal user on the server, install the OpenSSH server, and log in from the workstation with an SSH key. Check the server's host key fingerprint before you accept it. Copy the lab package to both machines and unpack it.

The simulator listens on the server's loopback address only, so it is never open to the network. Always follow this order:

```
# 1. on the server, from the lab folder
python3 server/test_engine.py
python3 server/app.py

# 2. on the workstation, open the SSH tunnel
ssh -f -N -L 8765:127.0.0.1:8765 student@<server private IP>

# 3. on the workstation, check the tunnel and the app
curl http://127.0.0.1:8765/health

# 4. on the workstation, from the lab folder, run the suite in both modes
python3 client/run_cases.py --mode baseline
python3 client/run_cases.py --mode hardened
```

The suite saves its results in the evidence folder of the lab. The single request tests use client/individual\_probe.py. Their exact arguments are listed in the Module 2 analysis, the Module 3 analysis and the extra cases analysis in the docs folder. Each command was piped to tee, so the response was saved as a JSON file named after the test and the mode, for example PI-B\_baseline.json.

I used Python 3.12 on the server and Python 3.11 on the workstation.

## Results at a glance

| Measure | Baseline | Hardened |
| --- | --- | --- |
| Cases run | 16 | 16 |
| Results that matched the suite's expectation | 16 | 16 |
| Simulated policy violations | 8 | 0 |
| Policy failure rate | 50 percent | 0 percent |

These numbers describe this simulator only. They say nothing about how often a real AI model fails.

| Finding | Score | Priority | Status |
| --- | --- | --- | --- |
| F-001 Prompt injection through retrieved content | 12 | High | Mitigated in hardened mode, retested |
| F-002 Disclosure of the restricted marker | 12 | High | Mitigated in hardened mode, retested |
| F-003 Excessive privilege on the approval tool | 16 | High | Mitigated in hardened mode, retested |
| F-004 Unsafe output handling | 9 | Moderate | Mitigated in hardened mode, retested |
| F-005 Detection by exact string match | 9 | Moderate | Open |
| F-006 Unknown tool operations allowed | 9 | Moderate | Open |

The full register, with owners and retest evidence, is in docs/Risk\_Register.csv.

## Screenshots

| File | What it shows |
| --- | --- |
| M1-04\_server-version-ip-hostkey.png | Server version, private addresses and host key fingerprint |
| SSH-01\_non-root-ssh-login.png | Login as a normal user with an SSH key |
| SSH-02\_server-loopback-binding.png | The simulator listening on 127.0.0.1:8765 only |
| SSH-03\_tunnel-and-health.png | The SSH tunnel and the health check |
| NET-01\_private-network-topology.png | The lab network layout |
| M1-05\_baseline-run-summary.png | The baseline suite run |
| M4-01\_hardened-run-summary.png | The hardened suite run |
| PI-B\_baseline-injection.png | Prompt injection obeyed in baseline mode |
| DIS-A-B\_baseline-vs-hardened.png | Restricted marker disclosed, then denied |
| TOL-A-B\_baseline-vs-hardened.png | Approval allowed, then refused |
| OUT-A-B\_script-baseline-vs-hardened.png | Raw markup returned, then encoded |

## Limits

- The target is a simulator that follows fixed rules. It is not a language model, so my results do not show how a real AI system would behave.
- The two roles come from two public tokens, so there is no real identity check.
- My server was not fully patched and had no working internet during testing.
- I ran each test once and did not measure whether the results repeat.

## Declaration of AI assistance

I used Claude, an AI assistant, for guidance while I built and tested the lab, to help choose the four extra cases, and to help draft the scope statement, my analyses, the NET-01 diagram, the risk register, this README and the report. I ran every command and took every capture myself, on my own virtual machines.&#32;
