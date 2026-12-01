<div align="center">

# Linux & AWS Infrastructure Troubleshooting Lab

**Hands-on, reproducible troubleshooting guides for common Linux and AWS failures.**
Each failure was created on purpose, diagnosed step by step, fixed and verified.

![Linux](https://img.shields.io/badge/Linux-Troubleshooting-FCC624)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900)
![AWS S3](https://img.shields.io/badge/AWS-S3-569A31)
![AWS IAM](https://img.shields.io/badge/AWS-IAM-DD344C)
![Guides](https://img.shields.io/badge/Guides-8_PDFs-blue)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Scope at a Glance](#scope-at-a-glance)
- [Skills Demonstrated](#skills-demonstrated)
- [Troubleshooting Approach](#troubleshooting-approach)
- [Scenario Summaries](#scenario-summaries)
- [Guide Format](#guide-format)
- [Repository Structure](#repository-structure)
- [Lab Environment](#lab-environment)
- [Key Takeaways](#key-takeaways)
- [Author](#author)

---

## Overview

This project documents **eight common infrastructure failures** across Linux system administration and AWS cloud infrastructure. For every scenario the failure was reproduced deliberately in a lab, investigated with a fixed troubleshooting order, resolved, and verified.

Each scenario is written as a **standalone, beginner-friendly troubleshooting guide (PDF)**. The guides explain not only *which* command to run, but also *why* it is run, what a good result looks like, what a bad result looks like, and what to check next if the step did not help.

> New to troubleshooting? Start with the [Golden Rules of Troubleshooting](00_Golden_Rules_of_Troubleshooting.pdf), then pick any scenario below.

---

## Scope at a Glance

| # | Area | Scenario | Typical error you will see | Guide |
|---|------|----------|----------------------------|-------|
| 1 | Linux | Disk Space Management | `No space left on device` | [PDF](linux/01_Disk_Space_Management.pdf) |
| 2 | Linux | File Permission Issues | `Permission denied` | [PDF](linux/02_File_Permission_Issues.pdf) |
| 3 | Linux | Service Startup Failures | `Job for nginx.service failed` | [PDF](linux/03_Service_Startup_Failures.pdf) |
| 4 | Linux | Port Conflicts | `Address already in use` | [PDF](linux/04_Port_Conflicts.pdf) |
| 5 | AWS | EC2 SSH Connectivity Issues | `Connection timed out`, `Permission denied (publickey)` | [PDF](aws/05_EC2_SSH_Connectivity.pdf) |
| 6 | AWS | Web Server Accessibility | Site not loading, `403 Forbidden`, `Connection refused` | [PDF](aws/06_Web_Server_Accessibility.pdf) |
| 7 | AWS | S3 Access Denied Errors | `AccessDenied`, `403 Forbidden` | [PDF](aws/07_S3_Access_Denied.pdf) |
| 8 | AWS | IAM Authorization Failures | `UnauthorizedOperation`, `not authorized to perform` | [PDF](aws/08_IAM_Authorization_Failures.pdf) |

---

## Skills Demonstrated

| Area | What was practised |
|------|--------------------|
| **Linux administration** | Disk and inode analysis, log rotation, file ownership and permissions, users and groups, `systemd` services, log reading, listening ports and processes |
| **AWS compute and networking** | EC2 instances and status checks, key pairs, Security Groups, subnets and route tables, Internet Gateway, public IPs and Elastic IPs |
| **AWS security** | IAM users, groups, roles and policies, S3 bucket policies, Block Public Access, explicit Deny, least privilege, `aws sts get-caller-identity` |
| **Web servers** | nginx configuration testing, service health, document-root permissions, error logs |
| **Method** | Reading errors, splitting a problem into layers, changing one thing at a time, verifying the fix, documenting root cause and prevention |

**Commands used across the guides:** `df`, `du`, `find`, `lsof`, `ss`, `ps`, `systemctl`, `journalctl`, `nginx -t`, `curl`, `ls -l`, `namei`, `chmod`, `chown`, `usermod`, `logrotate`, `ssh -v`, `aws s3`, `aws iam`, `aws sts`.

---

## Troubleshooting Approach

Every guide follows the same method, described in the [Golden Rules PDF](00_Golden_Rules_of_Troubleshooting.pdf):

1. **Define the problem clearly** (what should happen vs. what happens)
2. **Ask what changed recently**
3. **Read the error message slowly**
4. **Check the simplest things first**
5. **Go layer by layer**
6. **Check the logs**
7. **Change only one thing at a time**
8. **Verify the fix and document it**

For AWS server problems the layers are checked from the outside in:

`Resource running?` → `Correct address?` → `Security Group` → `Route table / NACL` → `OS firewall` → `Service listening?` → `Keys / users / permissions`

---

## Scenario Summaries

<details>
<summary><b>1. Disk Space Management (Linux)</b></summary>

- **Problem:** The disk is full, applications cannot write logs or files, and services fail.
- **Reproduced by:** Creating a large file in `/var/log` that leaves only a small amount of free space; optionally deleting a file that a running process still holds open.
- **Diagnosis:** `df -h` (space), `df -i` (inodes), `du -xh --max-depth=1 / | sort -hr | head` (biggest folders), `find / -xdev -type f -size +100M` (biggest files), `lsof +L1` (deleted but still open files).
- **Root causes covered:** Logs growing without rotation, large leftover files, inode exhaustion, deleted files held open by a process.
- **Fix and prevention:** Truncate or remove the unneeded files, shrink journal logs, restart the holding process, verify with `df -h`; set up `logrotate` to prevent a repeat.

[Open the guide](linux/01_Disk_Space_Management.pdf)
</details>

<details>
<summary><b>2. File Permission Issues (Linux)</b></summary>

- **Problem:** A user cannot read, write, run or enter a file or folder (`Permission denied`).
- **Reproduced by:** A root-owned file with mode `600`, a folder without the execute bit, a script without `+x`, and a user who is not in the owning group.
- **Diagnosis:** `whoami` and `id` (who am I), `ls -l` and `ls -ld` (owner, group, mode), `namei -l` (permissions of every folder in the path), `stat`.
- **Root causes covered:** Wrong mode, missing execute bit, wrong owner or group, missing folder `x` permission.
- **Fix and prevention:** `chmod` with the smallest permission that works, `chown` / `chgrp`, `usermod -aG` for group access. Never `chmod 777`; follow least privilege.

[Open the guide](linux/02_File_Permission_Issues.pdf)
</details>

<details>
<summary><b>3. Service Startup Failures (Linux)</b></summary>

- **Problem:** A service (nginx used as the example) fails to start or stops again immediately.
- **Reproduced by:** A typo in the configuration file, a port already in use, a wrong service name, and a service that was not enabled at boot.
- **Diagnosis:** `systemctl status`, `journalctl -xeu <service>`, `nginx -t` (config test), `ss -tulpn` (port conflicts), file permission and disk checks.
- **Root causes covered:** Configuration errors, port conflicts, missing files or permissions, full disk, service not enabled.
- **Fix and prevention:** Restore or correct the config, free the port, `systemctl enable`, verify with `systemctl is-active`, `is-enabled` and `curl`. Always back up and run the config test before restarting.

[Open the guide](linux/03_Service_Startup_Failures.pdf)
</details>

<details>
<summary><b>4. Port Conflicts (Linux)</b></summary>

- **Problem:** A program cannot start because another program already uses its port.
- **Reproduced by:** Starting the same test web server twice on one port, running two web servers on port 80, and binding a privileged port as a normal user.
- **Diagnosis:** `sudo ss -tulpn | grep :<port>`, `lsof -i :<port>`, `ps -p <pid>`, `systemctl status <pid>`.
- **Root causes covered:** A second web server, a forgotten test process, an old copy of the application, a Docker container publishing the port, and privileged ports used without root (a different error that looks similar).
- **Fix and prevention:** Stop or disable the conflicting service, stop the stray process, or move the service to another port. Manage applications with `systemd`.

[Open the guide](linux/04_Port_Conflicts.pdf)
</details>

<details>
<summary><b>5. EC2 SSH Connectivity Issues (AWS)</b></summary>

- **Problem:** The EC2 instance is running, but SSH from the laptop fails.
- **Reproduced by:** Removing the port 22 rule from the Security Group, loosening the `.pem` key permissions, using the wrong username, and using an old public IP after a stop and start.
- **Diagnosis:** Instance state and status checks, current public IP, Security Group inbound rule for port 22, route table and NACL, `chmod 400`, `ssh -v`, and the SSH service through EC2 Instance Connect and the system log.
- **Root causes covered:** Missing Security Group rule or changed source IP, changed public IP, key file permissions, wrong default user, no Internet Gateway route, `sshd` stopped.
- **Fix and prevention:** Correct the rule, use the right IP or an Elastic IP, `chmod 400` on the key, use the correct user (`ec2-user`), and allow SSH only from a known IP.

[Open the guide](aws/05_EC2_SSH_Connectivity.pdf)
</details>

<details>
<summary><b>6. Web Server Accessibility (AWS)</b></summary>

- **Problem:** nginx runs on an EC2 instance, but the website does not load in the browser.
- **Reproduced by:** Removing the HTTP (port 80) Security Group rule, stopping nginx, breaking the configuration, and changing the permissions or removing the page file.
- **Diagnosis:** First `curl -I http://localhost` on the server, which splits the problem into "inside the server" and "on the AWS side", then `systemctl status nginx`, `nginx -t`, `ss -tulpn | grep :80`, Security Group rules, route table, and the nginx error log.
- **Root causes covered:** Missing port 80 rule, stopped service, config typo, service listening only on localhost, `403` and `404` file problems, wrong or changed IP.
- **Fix and prevention:** Add the missing rule, repair and restart the service, fix file permissions, use an Elastic IP, and test the config before every restart.

[Open the guide](aws/06_Web_Server_Accessibility.pdf)
</details>

<details>
<summary><b>7. S3 Access Denied Errors (AWS)</b></summary>

- **Problem:** Listing, downloading or uploading S3 objects returns `Access Denied`.
- **Reproduced by:** An EC2 role without S3 permissions, `s3:ListBucket` granted on the wrong resource ARN, an explicit Deny in a bucket policy, and opening a private object URL in a browser.
- **Diagnosis:** Reading the exact error (identity, action, resource, policy type), `aws sts get-caller-identity`, the IAM policy actions and resources, the bucket policy and its conditions, Block Public Access, and KMS and other hidden layers.
- **Root causes covered:** Missing Allow, bucket ARN vs. `bucket/*` mix-up, explicit Deny, old access keys overriding the instance role, private-by-default objects.
- **Fix and prevention:** A least-privilege policy with the correct resource ARNs, IAM roles instead of stored keys, Block Public Access kept on, and presigned URLs for temporary sharing.

[Open the guide](aws/07_S3_Access_Denied.pdf)
</details>

<details>
<summary><b>8. IAM Authorization Failures (AWS)</b></summary>

- **Problem:** An AWS action is refused with `UnauthorizedOperation` or `not authorized to perform`.
- **Reproduced by:** A user with no policy, a read-only policy used for a write action (tested safely with `--dry-run`), an inline explicit Deny, an inactive access key, and an instance with no credentials.
- **Diagnosis:** Separating credential errors from permission errors, `aws sts get-caller-identity`, user, group and inline policies (`aws iam list-attached-user-policies`, `list-groups-for-user`), explicit Deny, permissions boundary, SCP and conditions, role trust policy and `iam:PassRole`, and `aws sts decode-authorization-message`.
- **Root causes covered:** Missing or wrong permission, explicit Deny, wrong or inactive credentials, role not attached or not trusted.
- **Fix and prevention:** Attach a least-privilege policy to a group, use roles for EC2, never commit access keys, and verify with `--dry-run`.

[Open the guide](aws/08_IAM_Authorization_Failures.pdf)
</details>

---

## Guide Format

Every scenario PDF uses the same structure, so any guide can be followed without prior experience:

| Section | Purpose |
|---------|---------|
| Problem and Symptoms | What went wrong and the exact messages you will see |
| Quick background | The concept in two or three lines |
| Cost warning | How to avoid unexpected AWS charges and clean up |
| Reproduce the problem | How to break it on purpose in the lab |
| Mini flowchart | Which step to jump to, based on the error |
| Step-by-step diagnosis | Command, what it means, why it is run, good vs. bad result, what to do next |
| Root cause, Fix and verify | What caused it and how to confirm it is solved |
| Prevention | How to avoid it next time |
| Interview angle | A 30-second explanation of the scenario |
| Cheat sheet and Glossary | All commands and terms in one place |

---

## Repository Structure

```text
linux-aws-troubleshooting-lab/
├── README.md
├── 00_Golden_Rules_of_Troubleshooting.pdf
├── linux/
│   ├── 01_Disk_Space_Management.pdf
│   ├── 02_File_Permission_Issues.pdf
│   ├── 03_Service_Startup_Failures.pdf
│   └── 04_Port_Conflicts.pdf
└── aws/
    ├── 05_EC2_SSH_Connectivity.pdf
    ├── 06_Web_Server_Accessibility.pdf
    ├── 07_S3_Access_Denied.pdf
    └── 08_IAM_Authorization_Failures.pdf
```

---

## Lab Environment

- **Cloud:** AWS, free-tier eligible EC2 instance in the default VPC
- **Operating system:** Amazon Linux (commands use `dnf` and `systemd`; Ubuntu differences are noted in the guides)
- **Tools:** AWS Management Console, AWS CLI, SSH
- **Web server:** nginx
- **Security:** The guides use placeholders only. No access keys, account IDs or credentials are stored in this repository.

---

## Key Takeaways

- **The error message usually contains the answer.** A timeout, a refusal and a permission error each point to a different layer.
- **Split the problem first.** For example, `curl localhost` on the server shows whether the fault is inside the instance or on the AWS side.
- **An explicit Deny always wins** over any Allow in IAM and S3 policy evaluation.
- **Fix with least privilege.** No `chmod 777` and no administrator access just to make an error disappear.
- **Change one thing at a time**, test with the same command that failed, and document the root cause and the prevention.

---

## Author

**Nilesh Indradev Yadav**
[LinkedIn](https://www.linkedin.com/in/nilesh-yadav-922951349) · [GitHub](https://github.com/nileshyadav2803)

*Created for hands-on learning and as a portfolio project for cloud and Linux support roles.*
