# Custom Network IDS Using Suricata

## Overview

This project demonstrates the implementation of a custom Network Intrusion Detection System (IDS) using Suricata 8.0.5 on Kali Linux. Custom rules were created to monitor and detect ICMP, HTTP, and SSH traffic, and alerts were generated and analyzed through Suricata logs.

---

## Objectives

* Understand the fundamentals of Intrusion Detection Systems (IDS).
* Deploy and configure Suricata.
* Create custom detection rules.
* Generate network traffic and observe alerts.
* Analyze logs produced by Suricata.

---

## Tools Used

* Kali Linux
* Suricata 8.0.5
* Ping
* Curl
* SSH
* Nano Editor

---

## Custom Rules

### ICMP Detection

```text
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)
```

### SSH Detection

```text
alert tcp any any -> any 22 (msg:"SSH Connection Detected"; sid:1000002; rev:1;)
```

### HTTP Detection

```text
alert http any any -> any any (msg:"HTTP Request Detected"; sid:1000003; rev:1;)
```

---

## Traffic Generation

### ICMP Traffic

```bash
ping 8.8.8.8
```

### HTTP Traffic

```bash
curl http://example.com
```

### SSH Traffic

```bash
ssh localhost
```

---

## Results

Suricata successfully detected:

* ICMP Ping Traffic
* HTTP Requests
* SSH Connections

Alerts were recorded in:

```text
/var/log/suricata/fast.log
```

Example alert:

```text
[**] [1:1000001:1] ICMP Ping Detected [**]
[**] [1:1000003:1] HTTP Request Detected [**]
```

---

## Project Structure

```
Custom-Network-IDS-Using-Suricata
│
├── README.md
├── rules
│   └── local.rules
├── screenshots
│   ├── 01_suricata_installed.png
│   ├── 02_custom_rules.png
│   ├── 03_configuration_test.png
│   ├── 04_suricata_running.png
│   └── 05_alerts_generated.png
```

---

## Conclusion

This project demonstrates the use of Suricata as an Intrusion Detection System (IDS) for monitoring network traffic. Custom rules were successfully implemented to detect ICMP, HTTP, and SSH activities, providing hands-on experience with an industry-standard network security tool.
