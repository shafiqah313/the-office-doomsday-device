
# The Office: Doomsday Device – Penetration Testing Report

**Student:** [Member's Name]  
**Section:** L01-B03  
**Target:** The Office: Doomsday Device (VulnHub)  
**Difficulty:** Easy  
**Date:** 30 December 2026

---

## 1. Introduction

This report presents the findings of a penetration testing exercise conducted on the vulnerable virtual machine known as **The Office: Doomsday Device**, available on VulnHub. The machine is based on the television series *The Office* and provides a boot-to-root Capture The Flag (CTF) challenge consisting of eight flags.

The main purpose of this assessment was to examine the target machine, identify accessible services, investigate potential security weaknesses and retrieve the available flags through different enumeration and exploitation techniques.

The testing environment was configured using VirtualBox with a host-only network connection. Kali Linux was used as the attacking machine to perform the assessment within an isolated laboratory environment.

| Item | Value |
|------|-------|
| Attacking Machine | Kali Linux |
| Attacker IP Address | `192.168.56.101` |
| Target IP Address | `192.168.56.106` |
| Network Configuration | VirtualBox Host-Only |
| Network Range | `192.168.56.0/24` |

> **Assessment Progress:** A total of 2 out of 8 flags were successfully obtained. The remaining services and potential attack vectors were also investigated.

---

## 2. Methodology

A structured penetration testing approach was applied throughout the assessment.

1. **Host Discovery** – Identify active devices within the configured network.
2. **Port and Service Scanning** – Determine accessible ports and identify running services.
3. **Service Enumeration** – Gather information from discovered services and investigate possible entry points.
4. **Exploitation** – Examine identified weaknesses and attempt to retrieve CTF flags.
5. **Documentation** – Record testing procedures, results and recommended improvements.

---

## 3. Host Discovery

The first stage involved identifying active devices within the VirtualBox host-only network. Network discovery tools were used to detect available hosts and obtain their IP and MAC addresses.

```bash
sudo netdiscover -r 192.168.56.0/24
sudo arp-scan --localnet --interface eth0
```

![Host discovery using netdiscover](screenshots/01-netdiscover.png.jpeg)

![ARP scan results](screenshots/02-arpscan.png.jpeg)

The discovery process identified three active hosts on the network. The address `192.168.56.1` belonged to the VirtualBox host-only gateway, while the attacking machine was confirmed to be using `192.168.56.101`.

Based on the available network information, the remaining host was identified as the target machine.

- **IP Address:** `192.168.56.106`
- **MAC Address:** `08:00:27:ED:5E:A4`
- **Network Interface:** Oracle VirtualBox NIC

---

## 4. Port and Service Scanning

After identifying the target IP address, a comprehensive TCP scan was conducted using Nmap. The scan examined all TCP ports and performed service and version detection.

```bash
sudo nmap -sC -sV -p- -e eth0 -oN nmap_full.txt 192.168.56.106
```

![Nmap full port scan results](screenshots/03-nmap.png.jpeg)

### 4.1 Identified Open Ports

| Port | Service | Version | Observation |
|------|---------|---------|-------------|
| 21/tcp | FTP | vsftpd 3.0.3 | Anonymous authentication was unsuccessful. |
| 22/tcp | SSH | Filtered | Direct access was restricted. |
| 80/tcp | HTTP | Apache 2.4.29 (Ubuntu) | `robots.txt` referenced `/nothingtoseehere`. |
| 18888/tcp | HTTP | Apache 2.4.29 / Koken CMS 0.22.24 | Hosted the Dunder Mifflin website. |
| 65533/tcp | HTTP | Apache 2.4.29 | The root directory returned a 403 Forbidden response. |

The results indicated that the web services provided the most useful information for further investigation. In particular, the Koken CMS installation on port 18888 was identified as an important area for additional testing.

---

## 5. Service Enumeration and Exploitation

This section describes the investigation performed on each discovered service, including the techniques used and the results obtained.

### 5.1 FTP Service – Port 21

The FTP service running on port 21 was examined to determine whether anonymous authentication was permitted.

```bash
ftp 192.168.56.106
```

An anonymous login attempt was performed using the following credentials:

```text
Username: anonymous
Password: (blank)
```

However, the server rejected the authentication request and returned:

```text
530 Login incorrect.
```

**Result:** Anonymous FTP access was not available. Valid login credentials would be required to access the service.

### 5.2 HTTP Service – Port 80

The web server hosted a Dunder Mifflin page displaying an under-construction message.

![Under Construction webpage on port 80](screenshots/04-port80.png.jpeg)

Although the page appeared to contain limited information, its source code was examined for hidden content and other potentially useful information.

#### 5.2.1 robots.txt Investigation

The `robots.txt` file was checked and contained a reference to:

```text
/nothingtoseehere
```

The directory was investigated further using Gobuster. However, the enumeration did not reveal any useful content.

#### 5.2.2 Flag 1 – Encoded HTML Comment

Further inspection of the webpage source revealed a hidden HTML comment containing an encoded string.

The decoding process involved several stages:

1. Extracting the hidden HTML comment.
2. Decoding the Base64 content.
3. Processing the resulting Morse code.
4. Translating the Morse code into readable text.

The following command was used:

```bash
curl -s http://192.168.56.106/ \
  | grep -oP '(?<=<!--).*?(?=-->)' \
  | tr -d '[:space:]' \
  | base64 -d \
  | python3 -I morse.py
```

A small Python script was used to assist with the final Morse code decoding stage.

![Flag 1 decoding evidence](screenshots/05-flag1.png.jpeg)

The decoded message contained a reference to Dwight and revealed the first flag.

```text
FLAG1: 8CAF9C64F9D1181206FEC7F40A7524B3
```

> **FLAG 1:** `8CAF9C64F9D1181206FEC7F40A7524B3`

### 5.3 HTTP Service – Port 65533

The web service on port 65533 was examined after the initial Nmap scan returned a 403 Forbidden response when accessing its root directory.

Gobuster was used to identify potentially accessible directories.

```bash
gobuster dir -u http://192.168.56.106:65533/ \
  -w /usr/share/wordlists/dirb/common.txt \
  -x txt,html,php -o gobuster_65533.txt
```

The enumeration identified a directory named `/secret`, which returned a 301 redirect response.

#### 5.3.1 Flag 2 – Discovery of the Secret Directory

The discovered directory was accessed using curl:

```bash
curl -s http://192.168.56.106:65533/secret/
```

![Flag 2 discovery evidence](screenshots/06-flag2.png.jpeg)

The response displayed a message confirming the discovery and included a reference to a Schrute Buck. The page also revealed the second flag.

```text
#FLAG2: 0a9025f72493da059a26db3acb0e2c42
```

> **FLAG 2:** `0a9025f72493da059a26db3acb0e2c42`

### 5.4 HTTP Service – Port 18888 (Koken CMS 0.22.24)

The service operating on port 18888 hosted a Dunder Mifflin-themed website powered by **Koken CMS version 0.22.24**.

![Koken CMS Dunder Mifflin website](screenshots/07-koken.png.jpeg)

This service was considered an important component of the assessment because the installed CMS version was outdated and had a publicly documented authenticated arbitrary file-upload vulnerability.

**Exploit Database:** [EDB-48706 – Koken CMS File Upload Vulnerability](https://www.exploit-db.com/exploits/48706)

#### 5.4.1 Information Collection

Several pages and API endpoints were examined to gather information about the website and its users.

| Information | Details |
|-------------|---------|
| Contact Email | `angela@dundermifflin.com` |
| Content Creator | Angela Martin |
| CMS | Koken CMS |
| CMS Version | 0.22.24 |

The contact email was discovered through the Essays → Information section and the `/api.php?/site` endpoint.

Further investigation of the gallery content revealed eleven Halloween costume images named after characters from the television series.

The names collected were:

```text
andy
creed
darryl
dwight
gabe
jim
kevin
meredith
michael
oscar
stanley
```

These names were considered possible usernames and were recorded for further investigation.

The information was collected through the following endpoints:

```bash
curl -s http://192.168.56.106:18888/feed/content/recent.rss

curl -s "http://192.168.56.106:18888/api.php?/content"
```

#### 5.4.2 Koken Administrator Login Investigation

Since the identified file-upload vulnerability required authenticated access, an attempt was made to determine whether the collected information could identify a valid administrator account.

The login API endpoint was examined using a POST request:

```bash
curl -s -X POST "http://192.168.56.106:18888/api.php?/sessions" \
  --data "email=angela@dundermifflin.com&password=x"
```

The server returned:

```json
{
  "error": "User not found.",
  "http": "404"
}
```

This response indicated that the contact email address was not registered as a valid login account.

Other email combinations based on the character names were also tested, but they returned the same user-not-found response.

As a result, the administrator account could not be identified through the information collected. Further investigation into credential recovery would be required before the authenticated file-upload vulnerability could be tested.

**Result:** Koken CMS 0.22.24 remained a potential entry point. However, exploitation was not completed because valid administrator credentials were not obtained.

---

## 6. Additional Enumeration and Investigation

Several other possible attack vectors were investigated to determine whether additional information or hidden content was available.

| Investigation Area | Tools / Techniques | Outcome |
|--------------------|-------------------|---------|
| `background.png` on port 80 | ExifTool, Strings, Binwalk, zsteg | No confirmed hidden information was discovered. |
| `image.jpg` in `/secret` | Steghide, Stegseek, Binwalk, appended-data inspection | No embedded or appended data was identified. |
| Koken original images | Direct access to `/storage/originals/` | Access was redirected through HTTP 302 protection. |
| Koken administrator login | Hydra with RockYou wordlist | No valid login account was identified; brute-force attempts were discontinued. |

### 6.1 Image File Analysis

The images obtained from the target were examined using different steganography and file-analysis utilities.

The purpose was to determine whether additional information had been concealed inside the image files.

However, the tests did not produce any confirmed hidden data. Some outputs generated by zsteg were considered false positives and were not treated as valid findings.

### 6.2 Koken Image Storage Investigation

The original image storage directory was also examined to determine whether the files could be accessed directly.

However, accessing `/storage/originals/` resulted in an HTTP 302 redirect response, preventing direct retrieval of the original files through the tested method.

### 6.3 Administrator Credential Investigation

An additional attempt was made to investigate the Koken administrator login using Hydra and the RockYou password list.

However, the previously tested email address was not a recognised account. Therefore, the login investigation did not provide a valid authentication path.

These unsuccessful attempts were documented because they helped narrow down the available investigation paths.

---

## 7. Security Findings and Recommendations

Based on the enumeration and testing activities, six security weaknesses were identified.

| ID | Security Finding | Severity | Description |
|----|------------------|----------|-------------|
| F-1 | Sensitive Information in HTML Source | Low | Encoded information was stored inside an HTML comment and could be recovered through source inspection and decoding. |
| F-2 | Exposed Hidden Directory | Medium | The `/secret` directory on port 65533 contained information that could be accessed without authentication. |
| F-3 | User Enumeration Through Login API | Medium | Different login responses could reveal whether an email address was registered in the application. |
| F-4 | Unauthenticated API Information Disclosure | Medium | The Koken site API exposed information such as the website owner's email address without requiring authentication. |
| F-5 | Outdated Koken CMS Installation | High | Koken CMS 0.22.24 was associated with a publicly documented authenticated file-upload vulnerability. |
| F-6 | Username Information Exposure | Low | Gallery content contained character-based names that could potentially assist username identification. |

### 7.1 Recommended Security Improvements

**F-1: Sensitive Information in HTML Source**

Any sensitive information should be removed from publicly accessible HTML source code, including comments. Encoding methods such as Base64 and Morse code should not be considered security measures.

**F-2: Exposed Hidden Directory**

Directories containing sensitive information should be protected with proper authentication and access control. Unnecessary directories should also be removed from public access.

**F-3: User Enumeration Through Login API**

The application should return consistent authentication error messages, such as "Invalid email or password", instead of indicating whether a particular user account exists.

**F-4: Unauthenticated API Information Disclosure**

API endpoints should be reviewed to ensure that only authorised users can retrieve sensitive information. Access restrictions should be implemented where necessary.

**F-5: Outdated Koken CMS Installation**

The CMS should be upgraded or replaced with a maintained version. File-upload functionality should also include appropriate file validation, access restrictions and secure storage practices.

**F-6: Username Information Exposure**

Publicly accessible content should be reviewed to prevent unnecessary disclosure of information that could be used to identify system accounts.

---

## 8. Conclusion

The penetration testing exercise provided an opportunity to examine the security of The Office: Doomsday Device virtual machine through network discovery, service scanning and web application enumeration.

During the assessment, two out of the eight available flags were successfully recovered. The first flag was obtained by identifying and decoding a hidden message within the HTML source code on port 80. The second flag was discovered through directory enumeration on port 65533, which exposed the `/secret` directory.

Further investigation was conducted on the Koken CMS installation running on port 18888. The assessment identified an outdated CMS version associated with a known authenticated file-upload vulnerability. However, the exploitation process could not be completed because valid administrator credentials were not obtained.

In addition to the flag recovery process, six security weaknesses were documented. These included information disclosure, exposed directories, username enumeration and the use of outdated CMS software.

Overall, the exercise demonstrated the importance of performing systematic enumeration before attempting exploitation. It also highlighted how publicly accessible information and outdated web applications can increase the security risks of a system.

---

## Appendix A – Flags Successfully Retrieved

| Flag | Flag Value | Location | Discovery Method |
|------|------------|----------|------------------|
| FLAG 1 | `8CAF9C64F9D1181206FEC7F40A7524B3` | Port 80 – HTML comment | Base64 and Morse code decoding |
| FLAG 2 | `0a9025f72493da059a26db3acb0e2c42` | Port 65533 – `/secret` | Directory enumeration |

## Appendix B – Tools Used

| Tool | Purpose |
|------|---------|
| Netdiscover | Discover active hosts on the network |
| ARP-scan | Identify devices and MAC addresses |
| Nmap | Perform port and service scanning |
| Gobuster | Discover hidden directories |
| Curl | Retrieve webpage content and interact with HTTP endpoints |
| FTP | Examine FTP service access |
| ExifTool | Inspect image metadata |
| Strings | Extract readable strings from files |
| Binwalk | Examine files for embedded data |
| Steghide | Investigate possible image steganography |
| Stegseek | Test steganography password candidates |
| zsteg | Analyse possible hidden data in images |
| Hydra | Investigate authentication weaknesses |
| Python | Assist with Morse code decoding |

---

**End of Report**

