

# Gobuster Master Academy

## 03 — Gobuster Modes

Welcome to the **Gobuster Modes** section.

This section explores Gobuster's enumeration modes in depth, from basic directory discovery to DNS enumeration, virtual host discovery, fuzzing, cloud storage enumeration, and TFTP.

Each mode is covered through dedicated lessons that explain its purpose, architecture, configuration, practical usage, and advanced techniques.

---

## Section Overview

This section contains **35 lessons** organized into five learning modules.

| Module | Topic | Lessons |
|---|---|---:|
| Part 01 | Introduction to Gobuster Modes | 4 |
| Part 02 | Directory Enumeration | 9 |
| Part 03 | DNS and VHost | 8 |
| Part 04 | Fuzzing | 7 |
| Part 05 | Cloud and TFTP | 7 |
| **Total** | | **35** |

---

## Learning Path

### Part 01 — Introduction

<text color="secondary" size="sm">Lessons 01–04 · Understanding Gobuster modes and choosing the right approach.</text>

| Lesson | Topic |
|---|---|
| [01 — Introduction to Gobuster Modes](Part_01_Introduction/01_Introduction_to_Gobuster_Modes.md) | Overview of available enumeration modes |
| [02 — Mode Architecture](Part_01_Introduction/02_Mode_Architecture.md) | Understanding how Gobuster modes work |
| [03 — Mode Selection](Part_01_Introduction/03_Mode_Selection.md) | Selecting modes based on assessment objectives |
| [04 — Choosing the Right Mode](Part_01_Introduction/04_Choosing_the_Right_Mode.md) | Practical mode selection methodology |

**Learning Objective:** Understand the purpose and differences between Gobuster modes before performing enumeration.

---

### Part 02 — Directory Enumeration

<text color="secondary" size="sm">Lessons 05–13 · Directory and file discovery, response analysis, and advanced directory enumeration.</text>

| Lesson | Topic |
|---|---|
| [05 — Directory Mode](Part_02_Directory_Enumeration/05_Directory_Mode.md) | Understanding directory mode |
| [06 — Basic Directory Scanning](Part_02_Directory_Enumeration/06_Basic_Directory_Scanning.md) | Performing basic directory scans |
| [07 — Extension Enumeration](Part_02_Directory_Enumeration/07_Extension_Enumeration.md) | Discovering files using extensions |
| [08 — Status Code Filtering](Part_02_Directory_Enumeration/08_Status_Code_Filtering.md) | Filtering HTTP responses |
| [09 — Response Length Analysis](Part_02_Directory_Enumeration/09_Response_Length_Analysis.md) | Analyzing response lengths |
| [10 — Authentication and Cookies](Part_02_Directory_Enumeration/10_Authentication_and_Cookies.md) | Authenticated directory enumeration |
| [11 — Custom Headers](Part_02_Directory_Enumeration/11_Custom_Headers.md) | Using custom HTTP headers |
| [12 — Recursive Enumeration](Part_02_Directory_Enumeration/12_Recursive_Enumeration.md) | Understanding recursive directory discovery |
| [13 — Advanced Directory Enumeration](Part_02_Directory_Enumeration/13_Advanced_Directory_Enumeration.md) | Combining directory enumeration techniques |

**Learning Objective:** Develop practical directory enumeration skills and understand how to interpret and validate discovered resources.

---

### Part 03 — DNS and VHost

<text color="secondary" size="sm">Lessons 14–21 · Subdomain discovery, DNS behavior, custom resolvers, and virtual host enumeration.</text>

| Lesson | Topic |
|---|---|
| [14 — DNS Mode](Part_03_DNS_and_VHost/14_DNS_Mode.md) | Understanding DNS enumeration |
| [15 — Subdomain Enumeration](Part_03_DNS_and_VHost/15_Subdomain_Enumeration.md) | Discovering subdomains |
| [16 — DNS Wildcard Detection](Part_03_DNS_and_VHost/16_DNS_Wildcard_Detection.md) | Identifying wildcard DNS behavior |
| [17 — Custom DNS Resolvers](Part_03_DNS_and_VHost/17_Custom_DNS_Resolvers.md) | Configuring DNS resolvers |
| [18 — IP and CNAME Resolution](Part_03_DNS_and_VHost/18_IP_and_CNAME_Resolution.md) | Understanding DNS resolution results |
| [19 — VHost Mode](Part_03_DNS_and_VHost/19_VHost_Mode.md) | Understanding virtual host enumeration |
| [20 — VHost vs DNS](Part_03_DNS_and_VHost/20_VHost_vs_DNS.md) | Comparing DNS and virtual hosts |
| [21 — Advanced VHost Enumeration](Part_03_DNS_and_VHost/21_Advanced_VHost_Enumeration.md) | Advanced virtual host workflows |

**Learning Objective:** Understand the relationship between DNS, hostnames, IP addresses, and web server virtual host configurations.

---

### Part 04 — Fuzzing

<text color="secondary" size="sm">Lessons 22–28 · Fuzz mode, FUZZ keyword placement, URL, header, body, and pattern-based fuzzing.</text>

| Lesson | Topic |
|---|---|
| [22 — Fuzz Mode Introduction](Part_04_Fuzzing/22_Fuzz_Mode_Introduction.md) | Introduction to Gobuster fuzz mode |
| [23 — FUZZ Keyword](Part_04_Fuzzing/23_FUZZ_Keyword.md) | Understanding the FUZZ placeholder |
| [24 — URL Fuzzing](Part_04_Fuzzing/24_URL_Fuzzing.md) | Testing URL input positions |
| [25 — Header Fuzzing](Part_04_Fuzzing/25_Header_Fuzzing.md) | Fuzzing HTTP headers |
| [26 — Body and POST Fuzzing](Part_04_Fuzzing/26_Body_and_POST_Fuzzing.md) | Fuzzing request bodies and POST data |
| [27 — Pattern-Based Fuzzing](Part_04_Fuzzing/27_Pattern_Based_Fuzzing.md) | Using pattern files for fuzzing |
| [28 — Advanced Fuzzing](Part_04_Fuzzing/28_Advanced_Fuzzing.md) | Combining advanced fuzzing techniques |

**Learning Objective:** Understand how Gobuster replaces input values and how fuzzing can be applied to different HTTP request components.

---

### Part 05 — Cloud and TFTP

<text color="secondary" size="sm">Lessons 29–35 · Cloud storage bucket enumeration and TFTP discovery.</text>

| Lesson | Topic |
|---|---|
| [29 — S3 Mode](Part_05_Cloud_and_TFTP/29_S3_Mode.md) | Understanding Amazon S3 enumeration |
| [30 — AWS Bucket Enumeration](Part_05_Cloud_and_TFTP/30_AWS_Bucket_Enumeration.md) | Enumerating potential S3 bucket names |
| [31 — GCS Mode](Part_05_Cloud_and_TFTP/31_GCS_Mode.md) | Understanding Google Cloud Storage enumeration |
| [32 — Google Cloud Enumeration](Part_05_Cloud_and_TFTP/32_Google_Cloud_Enumeration.md) | Practical GCS enumeration |
| [33 — TFTP Mode](Part_05_Cloud_and_TFTP/33_TFTP_Mode.md) | Understanding TFTP enumeration |
| [34 — TFTP File Enumeration](Part_05_Cloud_and_TFTP/34_TFTP_File_Enumeration.md) | Discovering files through TFTP |
| [35 — Cloud and TFTP Comparison](Part_05_Cloud_and_TFTP/35_Cloud_and_TFTP_Comparison.md) | Comparing cloud and TFTP enumeration |

**Learning Objective:** Understand Gobuster's cloud storage and TFTP modes, their use cases, and their limitations.

---

## Learning Methodology

Each module follows a progressive learning approach:

1. **Understand:** Learn the purpose and underlying concepts of the mode.
2. **Explore:** Study the mode's architecture and available options.
3. **Configure:** Understand the relevant command-line flags.
4. **Practice:** Execute commands in controlled environments.
5. **Analyze:** Interpret responses and identify meaningful results.
6. **Validate:** Verify discoveries independently.
7. **Apply:** Combine techniques into practical workflows.

---

## Recommended Learning Environment

| Component | Recommendation |
|---|---|
| Operating System | Kali Linux, Ubuntu, or WSL |
| Enumeration Tool | Gobuster |
| HTTP Testing | curl |
| DNS Analysis | dig / nslookup |
| Web Traffic Analysis | Burp Suite |
| Network Discovery | Nmap |
| Wordlists | SecLists |
| Practice Environment | Local labs and authorized targets |

---

## Practical Requirements

During this section, you should:

- Practice each Gobuster mode independently.
- Understand the purpose of each command-line option.
- Use appropriate wordlists.
- Analyze HTTP and DNS responses.
- Recognize false positives and wildcard behavior.
- Validate discoveries using independent tools.
- Document commands and results.
- Stay within explicitly authorized testing environments.

---

## Completion Checklist

- [ ] Complete Part 01 — Introduction
- [ ] Complete Part 02 — Directory Enumeration
- [ ] Complete Part 03 — DNS and VHost
- [ ] Complete Part 04 — Fuzzing
- [ ] Complete Part 05 — Cloud and TFTP
- [ ] Practice all major Gobuster modes
- [ ] Complete the practical exercises
- [ ] Review and validate enumeration results

---

## Official Resources

- [Gobuster — Official GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster — Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster — Official Releases](https://github.com/OJ/gobuster/releases)
- [SecLists — GitHub Repository](https://github.com/danielmiessler/SecLists)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

## Next Step

Start with:

**[01 — Introduction to Gobuster Modes](Part_01_Introduction/01_Introduction_to_Gobuster_Modes.md)**

Follow the lessons in order and complete the practical exercises before progressing to the next module.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

