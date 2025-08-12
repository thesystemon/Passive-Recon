## **🎯 Goal of Deep Recon**

To gather as much **passive and non-intrusive information** as possible about your target (and its infrastructure) without alerting them, and then **organize this intelligence** so you can plan focused exploitation.

---

## **1️⃣ Phase 1 – Target Definition**

Before you start, **define exactly what’s in-scope**.
Write down:

* **Primary domain(s)**
* **In-scope subdomains**
* **IP ranges** (if provided)
* **Allowed testing methods**
* **Any out-of-scope items** (important to avoid unnecessary trouble)

---

## **2️⃣ Phase 2 – Domain & Infrastructure Recon (Passive)**

This is where you start building your **intel file**.

### **2.1 WHOIS & Registrar Data**

* **Tools**: `whois`, `amass intel`, `whoxy.com`, `viewdns.info`
* **What to note**:

  * Registrar name
  * Registration & expiration date
  * Contact emails (may lead to breach data)
  * Name servers

---

### **2.2 DNS Recon**

* **Tools**: `dig`, `nslookup`, `dnsrecon`, `dnstwist`, `securitytrails`
* **What to note**:

  * **A**, **AAAA**, **MX**, **NS**, **TXT**, **SOA** records
  * **SPF**, **DKIM**, **DMARC** configs (look for misconfigs)
  * Subdomain enumeration findings (keep list for later)
  * Any unusual records (e.g., staging servers, old domains)

---

### **2.3 ASN (Autonomous System Number) Enumeration**

* **Tools**: `bgp.he.net`, `amass intel -asn`, `censys`
* **What to note**:

  * ASN number & ISP
  * All netblocks associated with the ASN
  * Hosting providers used

---

### **2.4 Certificate Transparency Logs**

* **Tools**: `crt.sh`, `Certspotter`, `Censys`
* **What to note**:

  * Subdomains from certificates
  * Expired / test certs (may indicate old servers)

---

### **2.5 Technology Fingerprinting**

* **Tools**: `wappalyzer`, `builtwith.com`, `whatweb`, `nmap -sV`
* **What to note**:

  * Web server, framework, CMS
  * Frontend libraries (may have known vulnerabilities)
  * Outdated tech stack

---

## **3️⃣ Phase 3 – OSINT Data Gathering**

This is where **Google Dorks, Shodan, and GitHub hunting** come in.

---

### **3.1 Google Dorks**

Examples:

```bash
site:target.com ext:log
site:target.com ext:sql | ext:db
site:target.com "index of /"
site:target.com inurl:admin
site:target.com intitle:"error"
```

**What to note**:

* Exposed files/folders
* Login panels
* Error messages revealing stack

---

### **3.2 GitHub Dorks**

Examples:

```
org:target.com password
org:target.com aws_access_key_id
org:target.com "PRIVATE KEY"
```

**What to note**:

* Leaked API keys, credentials
* Code snippets revealing endpoints

---

### **3.3 Shodan / Censys / ZoomEye**

Search for:

```
ssl.cert.subject.CN="target.com"
http.title:"target"
hostname:"target.com"
```

**What to note**:

* Open ports/services
* VPN endpoints
* IoT devices

---

## **4️⃣ Phase 4 – Subdomain Enumeration**

* **Tools**: `amass`, `assetfinder`, `subfinder`, `chaos`, `findomain`
* **What to note**:

  * Active subdomains (check live status with `httpx`)
  * Historical subdomains from `waybackurls`

---

## **5️⃣ Phase 5 – Archival Data**

* **Tools**: `web.archive.org`, `archive.today`, `waybackurls`
* **What to note**:

  * Old pages (login panels, staging sites)
  * Deprecated API endpoints
  * Disclosed file structures

---

## **6️⃣ Phase 6 – Email & Breach Data**

* **Tools**: `hunter.io`, `emailrep.io`, `dehashed.com`
* **What to note**:

  * Employee emails (check breach status)
  * Leaked passwords
  * Associated services (Slack, Jira, GitLab)

---

## **7️⃣ Phase 7 – Organizing Notes**

**Create a structure like this:**

```
📂 Target Recon
 ├── Domain_Info.txt
 │     - WHOIS
 │     - DNS records
 │     - SPF/DKIM/DMARC
 │
 ├── ASN_Info.txt
 │     - ASN numbers
 │     - Netblocks
 │
 ├── Subdomains.txt
 │     - Found via passive tools
 │     - Live subdomains
 │
 ├── Tech_Stack.txt
 │     - Frameworks, CMS, versions
 │
 ├── OSINT_Finds.txt
 │     - Google Dorks results
 │     - GitHub leaks
 │
 ├── Screenshots/
 │     - Login pages
 │     - Admin panels
 │
 ├── Wayback_Finds.txt
 │     - Old endpoints
 │
 ├── Breach_Data.txt
 │     - Employee emails + leak info
```

---

## **8️⃣ Bonus – Recon Automation**

You can combine tools:

```bash
amass enum -d target.com -o subdomains.txt
subfinder -d target.com >> subdomains.txt
httpx -l subdomains.txt -o live.txt
waybackurls < live.txt > urls.txt
```

---

Alright — here’s a **full ready-to-use Bug Bounty Recon Checklist** with both **standard** and **advanced** recon steps.
It’s built so you can **follow step-by-step**, execute commands directly, and take notes in a structured way to avoid missing any potential leads for big vulnerabilities.

---

## 🛡 **Bug Bounty Recon Checklist**

### **Phase 0 – Scope & Rules**

* [ ] **Read program scope** (domains, IP ranges, assets in/out of scope)
* [ ] **Save scope details in notes** (primary domains, allowed testing methods)
* [ ] **Record reporting format & communication channel**

---

### **Phase 1 – Domain & WHOIS Info**

**Goal**: Get basic ownership, registrar, and infrastructure details.

```bash
whois target.com
```

* [ ] Registrar, creation date, expiration date
* [ ] Admin contact emails
* [ ] Name servers
* [ ] DNSSEC enabled?
* [ ] Organization details

---

### **Phase 2 – DNS Recon**

**Goal**: Map DNS records for misconfigs.

```bash
dig A target.com
dig MX target.com
dig TXT target.com
dig NS target.com
dnsrecon -d target.com
```

* [ ] A / AAAA records (IPs)
* [ ] MX records (mail servers)
* [ ] SPF/DKIM/DMARC records
* [ ] CNAME / PTR records
* [ ] Misconfigured DNS entries

---

### **Phase 3 – ASN & Netblock Recon**

**Goal**: Discover IP ranges for passive scanning.

```bash
amass intel -asn <ASN>
```

* [ ] ASN numbers
* [ ] IP ranges
* [ ] Hosting providers

---

### **Phase 4 – Certificate Transparency (CT)**

**Goal**: Get subdomains from SSL certificates.

```bash
curl -s https://crt.sh/?q=%25.target.com&output=json
```

* [ ] New subdomains
* [ ] Expired/test certs
* [ ] Wildcard certs

---

### **Phase 5 – Technology Fingerprinting**

**Goal**: Identify backend/frontend technologies.

```bash
whatweb target.com
```

* [ ] Web server
* [ ] CMS/frameworks
* [ ] Libraries & versions
* [ ] Possible outdated tech

---

### **Phase 6 – Subdomain Enumeration**

**Passive:**

```bash
subfinder -d target.com -o subdomains.txt
amass enum -passive -d target.com -o amass.txt
assetfinder --subs-only target.com
```

**Active Validation:**

```bash
cat subdomains.txt | httpx -o live_subdomains.txt
```

* [ ] Merge & de-duplicate lists
* [ ] Identify live hosts
* [ ] Group by tech stack

---

### **Phase 7 – OSINT & Search Engine Recon**

**Google Dorks:**

```text
site:target.com ext:log
site:target.com "index of /"
site:target.com inurl:admin
```

**GitHub Dorks:**

```text
org:target.com password
org:target.com aws_access_key_id
```

**Shodan:**

```text
ssl.cert.subject.CN="target.com"
hostname:"target.com"
```

* [ ] Leaked keys/configs
* [ ] Admin panels
* [ ] Error messages

---

### **Phase 8 – Historical Data**

**Goal**: Recover old, exposed endpoints.

```bash
waybackurls target.com > wayback.txt
gau target.com > gau.txt
```

* [ ] Old login pages
* [ ] Deprecated APIs
* [ ] Unlinked directories

---

### **Phase 9 – Email & Breach Data**

**Goal**: Identify leaked employee credentials.

```bash
# Use hunter.io / dehashed (manual)
```

* [ ] Employee emails
* [ ] Password leaks
* [ ] Third-party service accounts

---

### **Phase 10 – Screenshotting & Documentation**

**Goal**: Keep visual evidence of findings.

```bash
gowitness file -f live_subdomains.txt
```

* [ ] Take screenshots of panels
* [ ] Save error pages
* [ ] Keep proof for reporting

---

## ⚡ **Advanced Recon Checklist**

This is where you dig deeper for hidden gold.

---

### **A1 – Passive JS File Analysis**

**Goal**: Extract hidden API endpoints from JavaScript.

```bash
cat live_subdomains.txt | subjs
cat js.txt | httpx | grep ".js" | while read url; do python3 linkfinder.py -i $url -o cli; done
```

* [ ] API keys
* [ ] Endpoints
* [ ] Secrets

---

### **A2 – Cloud Asset Enumeration**

**Goal**: Find cloud storage buckets.

```text
site:s3.amazonaws.com target
site:blob.core.windows.net target
```

* [ ] Publicly accessible buckets
* [ ] Misconfigured permissions

---

### **A3 – Mobile App Recon (if available)**

* [ ] Decompile APK/IPA
* [ ] Extract API endpoints
* [ ] Check embedded credentials

---

### **A4 – CDN & WAF Bypass**

* [ ] Identify real IP using Censys/Shodan
* [ ] Check DNS history with SecurityTrails

---

### **A5 – Non-Web Assets**

* [ ] FTP, SMTP, SSH banners
* [ ] SNMP public community strings

---

## 📂 **Recommended Note-Taking Structure**

Create a folder per target:

```
Target_Name/
 ├── scope.txt
 ├── whois.txt
 ├── dns.txt
 ├── asn.txt
 ├── subdomains.txt
 ├── live_hosts.txt
 ├── wayback.txt
 ├── github_leaks.txt
 ├── screenshots/
 ├── findings.txt
```

Use **Markdown (`.md`)** so you can format with headings, links, and screenshots.

---


