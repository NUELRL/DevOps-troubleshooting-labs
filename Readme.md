# DevOps Troubleshooting Labs

[![SadServers](https://img.shields.io/badge/Scenarios-SadServers-red?style=for-the-badge&logo=linux&logoColor=white)](https://sadservers.com)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.linux.org/)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)

I created this repository to document the DevOps troubleshooting problems I have solved. I include the symptoms I investigate, my diagnostic process, the root causes I identify, and the solutions I apply to restore services.

> **My scenario source:** I practice these troubleshooting challenges through [SadServers](https://sadservers.com/), which provides realistic Linux server troubleshooting environments for learning and practice.

## My Objectives

- I diagnose Linux system and service failures
- I practice Docker and Kubernetes troubleshooting
- I investigate networking, permissions, storage, and process issues
- I improve my command-line investigation workflow
- I build confidence working with production-like incidents

## My Tools and Technologies

- Linux and Bash
- Docker and containers
- Kubernetes
- Git and GitHub Actions
- AWS
- Terraform
- Ansible
- Networking and system administration tools

## My Scenario Difficulty Scale

| Difficulty | My Description |
|---|---|
| Easy | I use fundamentals to investigate straightforward symptoms and one primary cause |
| Medium | I follow multiple clues across broader investigations or interacting components |
| Hard | I tackle complex incidents, subtle failures, and deep system debugging |

## My Progress Tracker

I update my status as I complete each scenario.

| Scenario | Difficulty | Status | My Notes |
|---|:---:|:---:|---|
| Scenario 1 | Easy | In Progress | I will add the scenario name and my findings |
| Scenario 2 | Easy | Not Started | |
| Scenario 3 | Medium | Not Started | |
| Scenario 4 | Medium | Not Started | |
| Scenario 5 | Hard | Not Started | |

### My Status Legend

- Completed
- In Progress
- Not Started
- Blocked

## My Recommended Workflow

1. I read the scenario description and symptom information.
2. I inspect the environment before changing anything.
3. I record observations and form hypotheses.
4. I reproduce or isolate the issue.
5. I apply the smallest safe fix.
6. I verify that the service or system is healthy.
7. I document the root cause and the commands I used.

## My Investigation Checklist

- I check system logs and service status
- I inspect running processes and listening ports
- I verify disk, memory, CPU, and inode usage
- I review permissions and ownership
- I inspect environment variables and configuration files
- I check DNS, routing, firewall rules, and connectivity
- I validate container and Kubernetes states
- I review recent deployments and configuration changes

## My Contributing Format

I welcome contributions that follow this format for a new scenario:

- Add a clear scenario description
- State the objective and expected outcome
- List the required tools
- Record investigation steps and solution notes
- Identify any relevant caveats
- Update the progress table

## My Disclaimer

I use these labs only in test or disposable environments. I do not run destructive troubleshooting commands against production systems unless I have authorization and an approved rollback plan.

## My Credits

I source and adapt these troubleshooting scenarios from [SadServers](https://sadservers.com/). I give special thanks to the project for providing practical server troubleshooting challenges.

---

Happy debugging!
