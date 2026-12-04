

# Gobuster Master Academy — Practical Labs

A structured, hands-on learning path for mastering **Gobuster**, covering installation, directory enumeration, DNS discovery, virtual host discovery, fuzzing, cloud storage enumeration, TFTP, real-world assessment workflows, and automation.

This directory contains **36 practical labs organized into 7 learning sections**. Each lab builds on concepts introduced in previous exercises and progressively develops practical enumeration and assessment skills.

---

## Learning Objectives

By completing these labs, you will learn how to:

- Install, configure, and operate Gobuster.
- Manage wordlists and understand global options.
- Discover directories, files, and hidden web resources.
- Analyze HTTP status codes and response behavior.
- Perform authenticated content discovery.
- Enumerate DNS records and understand wildcard DNS.
- Discover and assess virtual hosts.
- Perform URL, parameter, header, and POST body fuzzing.
- Understand S3, GCS, and TFTP enumeration.
- Assess web applications and API endpoints.
- Build repeatable enumeration workflows.
- Automate scans with Bash and Python.
- Process, compare, and document scan results.
- Produce structured security assessment reports.

---

## Academy Structure

| Section | Topic | Labs |
|---|---|---:|
| Part 01 | Basics | 01–05 |
| Part 02 | Directory Enumeration | 06–11 |
| Part 03 | DNS and VHost | 12–16 |
| Part 04 | Fuzzing | 17–21 |
| Part 05 | Cloud and TFTP | 22–25 |
| Part 06 | Real-World Assessment | 26–31 |
| Part 07 | Automation | 32–36 |

---

## Part 01 — Basics

**Folder:** `Part_01_Basics/`

Learn the fundamentals of Gobuster, including installation, configuration, wordlist management, and global options.

| Lab | Topic | File |
|---:|---|---|
| 01 | Lab Environment | [01_Lab_Environment.md](Part_01_Basics/01_Lab_Environment.md) |
| 02 | Installation and Verification | [02_Installation_and_Verification.md](Part_01_Basics/02_Installation_and_Verification.md) |
| 03 | First Gobuster Scan | [03_First_Gobuster_Scan.md](Part_01_Basics/03_First_Gobuster_Scan.md) |
| 04 | Wordlist Management | [04_Wordlist_Management.md](Part_01_Basics/04_Wordlist_Management.md) |
| 05 | Global Options | [05_Global_Options.md](Part_01_Basics/05_Global_Options.md) |

## Part 02 — Directory Enumeration

**Folder:** `Part_02_Directory_Enumeration/`

Explore web content discovery, file extension discovery, HTTP response analysis, filtering, and authenticated enumeration.

| Lab | Topic | File |
|---:|---|---|
| 06 | Basic Directory Scan | [06_Basic_Directory_Scan.md](Part_02_Directory_Enumeration/06_Basic_Directory_Scan.md) |
| 07 | File Extension Discovery | [07_File_Extension_Discovery.md](Part_02_Directory_Enumeration/07_File_Extension_Discovery.md) |
| 08 | Status Code Analysis | [08_Status_Code_Analysis.md](Part_02_Directory_Enumeration/08_Status_Code_Analysis.md) |
| 09 | Response Length Filtering | [09_Response_Length_Filtering.md](Part_02_Directory_Enumeration/09_Response_Length_Filtering.md) |
| 10 | Authenticated Scanning | [10_Authenticated_Scanning.md](Part_02_Directory_Enumeration/10_Authenticated_Scanning.md) |
| 11 | Advanced Directory Scan | [11_Advanced_Directory_Scan.md](Part_02_Directory_Enumeration/11_Advanced_Directory_Scan.md) |

## Part 03 — DNS and VHost

**Folder:** `Part_03_DNS_and_VHost/`

Understand DNS subdomain discovery, wildcard DNS behavior, custom resolvers, and virtual host enumeration.

| Lab | Topic | File |
|---:|---|---|
| 12 | DNS Subdomain Discovery | [12_DNS_Subdomain_Discovery.md](Part_03_DNS_and_VHost/12_DNS_Subdomain_Discovery.md) |
| 13 | Wildcard DNS Handling | [13_Wildcard_DNS_Handling.md](Part_03_DNS_and_VHost/13_Wildcard_DNS_Handling.md) |
| 14 | Custom DNS Resolver | [14_Custom_Resolver.md](Part_03_DNS_and_VHost/14_Custom_Resolver.md) |
| 15 | VHost Discovery | [15_VHost_Discovery.md](Part_03_DNS_and_VHost/15_VHost_Discovery.md) |
| 16 | DNS vs VHost Assessment | [16_DNS_vs_VHost_Assessment.md](Part_03_DNS_and_VHost/16_DNS_vs_VHost_Assessment.md) |

## Part 04 — Fuzzing

**Folder:** `Part_04_Fuzzing/`

Learn how to use Gobuster's fuzzing capabilities to test URL paths, parameters, headers, request bodies, and patterns.

| Lab | Topic | File |
|---:|---|---|
| 17 | Basic URL Fuzzing | [17_Basic_URL_Fuzzing.md](Part_04_Fuzzing/17_Basic_URL_Fuzzing.md) |
| 18 | Parameter Fuzzing | [18_Parameter_Fuzzing.md](Part_04_Fuzzing/18_Parameter_Fuzzing.md) |
| 19 | Header Fuzzing | [19_Header_Fuzzing.md](Part_04_Fuzzing/19_Header_Fuzzing.md) |
| 20 | POST Body Fuzzing | [20_POST_Body_Fuzzing.md](Part_04_Fuzzing/20_POST_Body_Fuzzing.md) |
| 21 | Pattern-Based Fuzzing | [21_Pattern_Based_Fuzzing.md](Part_04_Fuzzing/21_Pattern_Based_Fuzzing.md) |

## Part 05 — Cloud and TFTP

**Folder:** `Part_05_Cloud_and_TFTP/`

Explore Gobuster's cloud storage and TFTP enumeration capabilities, with emphasis on understanding their use cases and authorization requirements.

| Lab | Topic | File |
|---:|---|---|
| 22 | AWS S3 Enumeration | [22_AWS_S3_Enumeration.md](Part_05_Cloud_and_TFTP/22_AWS_S3_Enumeration.md) |
| 23 | GCS Bucket Enumeration | [23_GCS_Bucket_Enumeration.md](Part_05_Cloud_and_TFTP/23_GCS_Bucket_Enumeration.md) |
| 24 | TFTP File Discovery | [24_TFTP_File_Discovery.md](Part_05_Cloud_and_TFTP/24_TFTP_File_Discovery.md) |
| 25 | Cloud Storage Assessment | [25_Cloud_Storage_Assessment.md](Part_05_Cloud_and_TFTP/25_Cloud_Storage_Assessment.md) |

## Part 06 — Real-World Assessment

**Folder:** `Part_06_Real_World/`

Combine Gobuster techniques in practical assessment scenarios involving web applications, APIs, internal applications, authentication, and multi-mode workflows.

| Lab | Topic | File |
|---:|---|---|
| 26 | Web Application Assessment | [26_Web_Application_Assessment.md](Part_06_Real_World/26_Web_Application_Assessment.md) |
| 27 | API Endpoint Discovery | [27_API_Endpoint_Discovery.md](Part_06_Real_World/27_API_Endpoint_Discovery.md) |
| 28 | Internal Web Applications | [28_Internal_Web_Applications.md](Part_06_Real_World/28_Internal_Web_Applications.md) |
| 29 | Authentication Assessment | [29_Authentication_Assessment.md](Part_06_Real_World/29_Authentication_Assessment.md) |
| 30 | Multi-Mode Enumeration | [30_Multi_Mode_Enumeration.md](Part_06_Real_World/30_Multi_Mode_Enumeration.md) |
| 31 | Full Assessment | [31_Full_Assessment.md](Part_06_Real_World/31_Full_Assessment.md) |

## Part 07 — Automation

**Folder:** `Part_07_Automation/`

Develop repeatable workflows using Bash and Python, automate batch scans, process results, and complete the final assessment project.

| Lab | Topic | File |
|---:|---|---|
| 32 | Bash Automation | [32_Bash_Automation.md](Part_07_Automation/32_Bash_Automation.md) |
| 33 | Python Automation | [33_Python_Automation.md](Part_07_Automation/33_Python_Automation.md) |
| 34 | Batch Scanning | [34_Batch_Scanning.md](Part_07_Automation/34_Batch_Scanning.md) |
| 35 | Result Processing | [35_Result_Processing.md](Part_07_Automation/35_Result_Processing.md) |
| 36 | Final Project | [36_Final_Project.md](Part_07_Automation/36_Final_Project.md) |

---

## Recommended Learning Path

Follow the labs in numerical order.

1. Complete the fundamentals before moving into enumeration.
2. Practice each Gobuster mode in an authorized environment.
3. Record commands and observations.
4. Verify interesting results manually.
5. Complete the automation exercises.
6. Finish with Lab 36 and produce a final assessment report.

Do not skip the practical exercises. Understanding why a command works is more important than memorizing its syntax.

---

## Requirements

- Linux environment or WSL.
- Gobuster installed.
- Internet access where required for installation and documentation.
- Appropriate wordlists.
- Python 3 for automation exercises.
- Bash-compatible shell.
- Local training applications or explicitly authorized test environments for practical exercises.

Check the options supported by your installed version before executing commands:

```bash
gobuster version
gobuster help
gobuster MODE --help
```

---

## Responsible Use

This academy is intended for education and authorized security testing.

Only assess systems that you own or have explicit permission to test.

- Do not scan unauthorized public targets.
- Do not enumerate third-party cloud resources without permission.
- Do not perform destructive testing.
- Respect rate limits and assessment scope.
- Protect credentials, cookies, and other sensitive data.
- Verify discoveries before reporting security implications.

Gobuster is a content discovery tool. Its output alone does not establish that a vulnerability exists.

---

## Completion

**36 Labs · 7 Parts · 1 Final Project**

The goal of this academy is to develop practical Gobuster skills, improve technical judgment, and build the ability to perform structured content discovery assessments independently.

**Gobuster Master Academy — Practical Labs**

