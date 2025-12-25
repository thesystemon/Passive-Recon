# PASSIVE RECONNAISSANCE METHODOLOGY  
*Complete Professional Reconnaissance Framework for Bug Bounty & Red Teaming*

---

## ? PASSIVE RECON - STEP 1: WHOIS ENUMERATION

### ? Objective
Identify domain ownership, registrar, DNS provider, domain age, and security posture without interacting with target infrastructure.

### ? Tools Used
- `whois`

### ? Commands Used
```bash
whois atlascopco.com
# (Replace atlascopco.com with target domain)
```

### ? Data Collected from WHOIS Output
- Domain name
- Registrar
- Domain creation date
- Domain expiry date
- Name servers
- Domain status
- DNSSEC status

### ? What to Analyze (Checklist)
1. **Domain Age**
   - Old domain → possible legacy systems
   - New domain → possible startup / weak security

2. **Registrar**
   - Enterprise registrar (CSC, MarkMonitor) → mature organization
   - Cheap registrar → possible weak governance

3. **Name Servers**
   - Identify DNS provider
   - Leads to:
     - Cloud provider discovery
     - CDN identification
     - Subdomain mapping

4. **Domain Status**
   - `clientTransferProhibited` → domain protected
   - Missing protection → takeover risk (rare)

5. **DNSSEC**
   - Signed → better security hygiene
   - Unsigned → report-level observation

### ? Example Finding (Atlascopco)
- Registrar: CSC Corporate Domains (enterprise-grade)
- Domain age: Since 1995 (legacy attack surface possible)
- DNS provider: CSC DNS
- Security posture: High maturity

### ? Output (Methodology Writing Style)
WHOIS enumeration revealed that the target domain is owned and managed by an enterprise-grade registrar with long-term domain ownership, indicating mature governance. The age of the domain suggests potential legacy subdomains and applications.

---

## ? PASSIVE RECON - STEP 2: DNS RECONNAISSANCE

### ? Objective
Enumerate DNS records to identify hosting infrastructure, mail setup, security controls (SPF/DKIM/DMARC), and exposed or unusual DNS entries using passive methods.

### ? Tools Used
- `dig`
- `nslookup`
- `dnsrecon`
- `dnstwist`
- SecurityTrails (web)

### ? Commands Used
```bash
# A Record (IPv4)
dig atlascopco.com A +short

# AAAA Record (IPv6)
dig atlascopco.com AAAA +short

# NS Records
dig atlascopco.com NS +short

# MX Records
dig atlascopco.com MX +short

# TXT Records (SPF/DKIM/DMARC)
dig atlascopco.com TXT +short

# SOA Record
dig atlascopco.com SOA +short

# Full DNS Recon (Passive Mode)
dnsrecon -d atlascopco.com -t std

# DNS Mis-typed/Lookalike Domains
dnstwist atlascopco.com
```

### ? Web Tool
- SecurityTrails: https://securitytrails.com/domain/atlascopco.com/dns

### ? What to Note/Record
- **DNS Records Observed:**
  - A/AAAA → Hosting & CDN indication
  - NS → DNS provider
  - MX → Email infrastructure
  - TXT → Security controls
  - SOA → DNS authority & refresh timings

- **Email Security Controls (TXT Records):**
  - SPF (`v=spf1`, check for `~all` or `-all`)
  - DKIM (`selector._domainkey.atlascopco.com`)
  - DMARC (`_dmarc.atlascopco.com`, check for `p=none`)

- **Subdomain/DNS Findings:**
  - Subdomains discovered via `dnsrecon`, SecurityTrails historical data
  - Maintain separate subdomain list for later phases

- **Unusual/High-Value Indicators:**
  - Old or legacy subdomains
  - Non-standard TXT records
  - Third-party services
  - Mail gateways
  - Staging/test references in DNS
  - Multiple cloud vendors in records

### ? Example Observation (Reporting Style)
DNS reconnaissance revealed enterprise-managed name servers and multiple DNS records indicating a distributed infrastructure. TXT records expose email authentication mechanisms, which should be further evaluated for misconfigurations. Subdomain artifacts were identified and preserved for later analysis.

### ? Output (Bug Bounty Notes)
- DNS provider identified
- Cloud/CDN hints collected
- Email security posture noted
- Subdomain list created
- No active interaction performed

**? STEP 2 COMPLETE**  
*No scanning. No exploitation. Pure passive intelligence.*

---

## ? PASSIVE RECON - STEP 3: ASN ENUMERATION

### ? Objective
Identify ASN ownership, ISP/hosting providers, and all IP netblocks associated with the target organization to understand infrastructure scale and attack surface.

### ? Tools Used
- bgp.he.net (web)
- amass
- Censys

### ? Commands/Queries Used
```bash
# ASN Enumeration using Amass
amass intel -org "Atlas Copco"
amass intel -asn <ASN_NUMBER>

# Netblock Enumeration via Amass
amass intel -asn <ASN_NUMBER> -ip

# Censys CLI (if configured)
censys search "asn:<ASN_NUMBER>"
```

### ? Web Queries
- **BGP:** https://bgp.he.net/domain/atlascopco.com
- **Censys:** https://search.censys.io/search?resource=hosts&q=asn:<ASN_NUMBER>

### ? What to Note/Record
- **ASN Details:**
  - ASN Number
  - Organization/ISP name
  - Country
  - Registration details

- **Netblocks:**
  - IPv4 ranges
  - IPv6 ranges
  - Size of IP space
  - Historical vs current ranges
  - Store netblocks for later correlation with subdomains & hosts

- **Hosting & Infrastructure Providers:**
  - Cloud providers (AWS/Azure/GCP)
  - CDNs
  - On-prem vs cloud indicators
  - Multiple ASN usage (hybrid infra)

- **High-Value Observations:**
  - Multiple ASNs → complex infrastructure
  - Cloud ASNs → ephemeral assets possible
  - Third-party ASNs → supply-chain exposure
  - Old netblocks → legacy systems

### ? Example Observation (Report Style)
ASN enumeration revealed multiple netblocks associated with enterprise and cloud service providers, indicating a distributed and hybrid infrastructure model. Identified IP ranges have been preserved for correlation with exposed services in later phases.

### ? Output (Bug Bounty Notes)
- ASN(s) identified
- Netblocks mapped
- Hosting providers confirmed
- No active probing performed

**? STEP 3 COMPLETE**  
*Passive. Repeatable. Professional.*

---

## ? PASSIVE RECON - STEP 4: CERTIFICATE TRANSPARENCY LOG ENUMERATION

### ? Objective
Identify subdomains, legacy assets, and historical infrastructure by analyzing publicly logged TLS certificates.

### ? Tools Used
- crt.sh
- Certspotter
- Censys

### ? Commands/Queries Used
```bash
# crt.sh (CLI)
curl -s "https://crt.sh/?q=%25.atlascopco.com&output=json" | jq -r '.[].name_value' | sort -u

# Certspotter (CLI)
curl -s "https://api.certspotter.com/v1/issuances?domain=atlascopco.com&include_subdomains=true&expand=dns_names" | jq -r '.[].dns_names[]' | sort -u

# Censys CLI
censys search "parsed.names:atlascopco.com"
```

### ? Web Queries
- **crt.sh:** https://crt.sh/?q=%25.atlascopco.com
- **Certspotter:** https://certspotter.com/api/v1/issuances?domain=atlascopco.com&include_subdomains=true&expand=dns_names
- **Censys:** https://search.censys.io/certificates?q=parsed.names:atlascopco.com

### ? What to Note/Record
- **Subdomains Identified:**
  - All unique DNS names from certificates
  - Wildcard entries
  - Non-public or forgotten subdomains
  - Maintain deduplicated subdomain list for later phases

- **Certificate Metadata:**
  - Issuer (Let's Encrypt/DigiCert/Internal CA)
  - Validity period
  - Certificate transparency log source

- **High-Value Indicators:**
  - Expired certificates
  - Old issuance dates
  - Test/staging domain patterns
  - Deprecated naming conventions

- **Legacy Infrastructure Clues:**
  - Certificates referencing decommissioned services
  - Non-cloud naming styles
  - Internal service exposure

### ? Example Observation (Report Style)
Certificate transparency analysis revealed multiple subdomains, including legacy and expired certificate entries, indicating historical infrastructure that may no longer be actively maintained.

### ? Output (Bug Bounty Notes)
- Subdomains extracted from CT logs
- Expired/test certificates identified
- Legacy asset indicators preserved
- No direct interaction with target systems

**? STEP 4 COMPLETE**  
*Passive. Repeatable. Recon-grade.*

---

## ? PASSIVE RECON - STEP 5: TECHNOLOGY FINGERPRINTING

### ? Objective
Identify web server, frameworks, CMS, frontend libraries, and technology stack to assess potentially outdated or vulnerable components.

### ? Tools Used
- Wappalyzer (browser extension)
- BuiltWith (web)
- whatweb
- nmap -sV (for service version only)

### ? Commands Used
```bash
# WhatWeb
whatweb https://www.atlascopco.com

# WhatWeb (Verbose)
whatweb -v https://www.atlascopco.com

# Nmap Service & Version Detection
nmap -sV atlascopco.com
```

### ? Web Tools
- **BuiltWith:** https://builtwith.com/atlascopco.com
- **Wappalyzer:** Browser extension on target website

### ? What to Note/Record
- **Web Server & Backend:**
  - Web server (Apache/Nginx/IIS)
  - Reverse proxy/load balancer
  - Application framework

- **CMS/Platform:**
  - CMS name (if any)
  - Enterprise platforms
  - Custom-built applications

- **Frontend Technologies:**
  - JavaScript frameworks
  - UI libraries
  - Analytics & tracking scripts
  - Frontend libraries may map to known CVEs later

- **Third-Party Services:**
  - Tag managers
  - Monitoring tools
  - CDN/WAF indicators

- **Outdated or Legacy Tech:**
  - Old framework versions
  - Deprecated libraries
  - Legacy CMS components

- **High-Value Indicators:**
  - Multiple frameworks → complex attack surface
  - Legacy JS libraries → client-side vulnerability potential
  - Custom applications → logic flaws possible

### ? Example Observation (Report Style)
Technology fingerprinting revealed a multi-layered web stack utilizing modern frontend frameworks and enterprise-grade infrastructure. Identified libraries and components should be reviewed for version-specific vulnerabilities in later testing phases.

### ? Output (Bug Bounty Notes)
- Tech stack identified
- Frontend libraries documented
- Potential outdated components noted
- No exploitation performed

**? STEP 5 COMPLETE**  
*Documented. Repeatable. Professional-grade.*

---

## ? PASSIVE RECON - STEP 6: GOOGLE DORKING (ADVANCED)

### ? Objective
Leverage search engine indexing to identify exposed sensitive files, misconfigurations, admin panels, error disclosures, credentials, and legacy assets.

### ? Tools Used
- Google Search
- Google Advanced Operators

### ? Advanced Google Dorks (Categorized)

#### 1. Sensitive Files & Data Exposure (HIGH IMPACT)
```
site:atlascopco.com ext:log
site:atlascopco.com ext:txt "password"
site:atlascopco.com ext:sql | ext:db | ext:sqlite
site:atlascopco.com ext:bak | ext:backup | ext:old
site:atlascopco.com ext:dump
site:atlascopco.com ext:env
site:atlascopco.com ext:config
site:atlascopco.com "DB_PASSWORD"
```

#### 2. Directory Listing & File Browsing
```
site:atlascopco.com "index of /"
site:atlascopco.com intitle:"index of"
site:atlascopco.com "parent directory"
```

#### 3. Admin Panels & Auth Endpoints
```
site:atlascopco.com inurl:admin
site:atlascopco.com inurl:login
site:atlascopco.com inurl:dashboard
site:atlascopco.com inurl:portal
site:atlascopco.com intitle:"Admin Login"
site:atlascopco.com inurl:auth
```

#### 4. Error Messages & Stack Traces (VERY IMPORTANT)
```
site:atlascopco.com intitle:"error"
site:atlascopco.com "exception"
site:atlascopco.com "stack trace"
site:atlascopco.com "fatal error"
site:atlascopco.com "NullPointerException"
site:atlascopco.com "SQL syntax"
site:atlascopco.com "Unhandled Exception"
```

#### 5. API & Developer Endpoints
```
site:atlascopco.com inurl:api
site:atlascopco.com inurl:v1 | inurl:v2
site:atlascopco.com "swagger"
site:atlascopco.com "openapi"
site:atlascopco.com intitle:"Swagger UI"
```

#### 6. Cloud & DevOps Leaks
```
site:atlascopco.com "AWS_ACCESS_KEY"
site:atlascopco.com "S3_BUCKET"
site:atlascopco.com "firebase"
site:atlascopco.com "azurewebsites.net"
site:atlascopco.com ".s3.amazonaws.com"
```

#### 7. Credentials & Secrets (RARE but CRITICAL)
```
site:atlascopco.com "username" "password"
site:atlascopco.com "api_key"
site:atlascopco.com "secret"
site:atlascopco.com ".git"
site:atlascopco.com ".git/config"
```

#### 8. Test/Staging/Legacy Environments
```
site:atlascopco.com inurl:test
site:atlascopco.com inurl:staging
site:atlascopco.com inurl:dev
site:atlascopco.com inurl:old
```

### ? What to Note/Record
- **Exposed Assets:**
  - Files
  - Directories
  - Backups
  - Configs

- **Authentication Surfaces:**
  - Login panels
  - Admin pages
  - Internal portals

- **Information Disclosure:**
  - Error messages
  - Stack traces
  - Internal IPs
  - File paths

- **High-Severity Indicators:**
  - Credentials
  - API keys
  - Cloud resources
  - Source code access

### ? Example Observation (Report Style)
Google dorking revealed indexed error messages, legacy paths, and exposed resources that may disclose sensitive implementation details. Identified assets have been documented for further validation.

### ? Output (Bug Bounty Notes)
- Dorks executed
- URLs captured
- Severity tagged
- No interaction beyond search engine indexing

**? STEP 6 COMPLETE**  
*Passive. High-impact. Real hunter methodology.*

**? Pro Tip:** Most critical bugs are found before touching Burp.

---

## ? PASSIVE RECON - STEP 7: GITHUB DORKING (ADVANCED)

### ? Objective
Identify leaked credentials, API keys, internal endpoints, configuration files, and sensitive code artifacts in public GitHub repositories.

### ? Tools Used
- GitHub Search (web)
- GitHub Advanced Search Operators

### ? Advanced GitHub Dorks (Categorized)

#### 1. Organization/Domain Based Searches (CORE)
```
org:atlascopco
"atlascopco.com"
"@atlascopco.com"
```

#### 2. Credentials & Secrets (CRITICAL)
```
org:atlascopco password
org:atlascopco passwd
org:atlascopco secret
org:atlascopco credentials
org:atlascopco api_key
org:atlascopco apikey
org:atlascopco token
org:atlascopco access_token
```

#### 3. Cloud Provider Secrets (VERY HIGH IMPACT)
```
# AWS
org:atlascopco aws_access_key_id
org:atlascopco aws_secret_access_key
org:atlascopco s3.amazonaws.com

# Azure
org:atlascopco AzureWebJobsStorage
org:atlascopco DefaultEndpointsProtocol

# GCP
org:atlascopco "google_api_key"
org:atlascopco "client_secret"
```

#### 4. Private Keys & Certificates (EXTREME)
```
org:atlascopco "PRIVATE KEY"
org:atlascopco "BEGIN RSA PRIVATE KEY"
org:atlascopco "BEGIN OPENSSH PRIVATE KEY"
org:atlascopco ".pem"
org:atlascopco ".pfx"
```

#### 5. Configuration & Environment Files
```
org:atlascopco .env
org:atlascopco config.php
org:atlascopco application.properties
org:atlascopco settings.py
org:atlascopco docker-compose.yml
org:atlascopco values.yaml
```

#### 6. Database & Backend References
```
org:atlascopco jdbc:
org:atlascopco mongodb://
org:atlascopco mysql://
org:atlascopco postgres
org:atlascopco "DB_PASSWORD"
org:atlascopco "DATABASE_URL"
```

#### 7. API Endpoints & Internal Services
```
org:atlascopco /api/
org:atlascopco api/v1
org:atlascopco api/v2
org:atlascopco internal
org:atlascopco localhost
org:atlascopco 127.0.0.1
```

#### 8. Authentication & Security Logic
```
org:atlascopco oauth
org:atlascopco jwt
org:atlascopco bearer
org:atlascopco saml
org:atlascopco "Authorization:"
```

#### 9. CI/CD & DevOps Leakage
```
org:atlascopco .github/workflows
org:atlascopco Jenkinsfile
org:atlascopco gitlab-ci.yml
org:atlascopco webhook
```

#### 10. Deleted/Old Secrets (ADVANCED)
```
org:atlascopco password filename:.history
org:atlascopco secret filename:.bak
org:atlascopco "TODO: remove"
```

### ? What to Note/Record
- **Leaked Secrets:**
  - API keys
  - Tokens
  - Passwords
  - Private keys

- **Code Intelligence:**
  - Internal endpoints
  - API paths
  - Auth mechanisms
  - Business logic hints

- **Repository Metadata:**
  - Repo name
  - File path
  - Commit history
  - Contributor identity

- **Severity Indicators:**
  - Valid secrets
  - Production references
  - Cloud credentials
  - Internal service URLs

### ? Example Observation (Report Style)
GitHub reconnaissance identified publicly accessible repositories containing configuration artifacts and code references that may expose sensitive implementation details and credentials. Identified items have been documented for validation.

### ? Output (Bug Bounty Notes)
- Dorks executed
- Repositories bookmarked
- Secrets redacted and logged
- Passive-only analysis performed

**? STEP 7 COMPLETE**  
*High-impact. Passive. Professional-grade recon.*

**? Pro Hunter Mindset:** GitHub is the #1 source of P1 bugs after Google.

---

## ? PASSIVE RECON - STEP 8: SHODAN SEARCH & INTERNET EXPOSURE ANALYSIS

### ? Objective
Identify internet-exposed assets, including open ports, services, VPN endpoints, management panels, DevOps tools, monitoring stacks, and IoT devices.

### ? Tools Used
- Shodan (web/CLI)

### ? Core Shodan Searches (Target-Based)
```
# SSL Certificate CN
ssl.cert.subject.CN="atlascopco.com"

# Hostname Enumeration
hostname:"atlascopco.com"
hostname:".atlascopco.com"

# HTTP Title Search
http.title:"Atlas Copco"
http.title:"atlascopco"

# Organization-Based Search
org:"Atlas Copco"

# Open Ports & Services
ssl.cert.subject.CN="atlascopco.com" port:443
hostname:"atlascopco.com" port:80,443,8080,8443

# VPN Gateways
ssl.cert.subject.CN="atlascopco.com" vpn
product:"FortiGate" hostname:"atlascopco.com"
product:"Pulse Secure" hostname:"atlascopco.com"
product:"Cisco ASA" hostname:"atlascopco.com"
product:"GlobalProtect" hostname:"atlascopco.com"

# DevOps/Admin Interfaces
product:"Jenkins" hostname:"atlascopco.com"
product:"Docker" hostname:"atlascopco.com"
port:2375 hostname:"atlascopco.com"
product:"Kubernetes" hostname:"atlascopco.com"
port:10250 hostname:"atlascopco.com"
product:"GitLab" hostname:"atlascopco.com"

# Monitoring/Logging Platforms
product:"Splunk" hostname:"atlascopco.com"
product:"Kibana" hostname:"atlascopco.com"
product:"Elasticsearch" hostname:"atlascopco.com"
http.title:"Datadog" hostname:"atlascopco.com"

# Databases & Message Queues
product:"MySQL" hostname:"atlascopco.com"
product:"PostgreSQL" hostname:"atlascopco.com"
product:"MongoDB" hostname:"atlascopco.com"
product:"Redis" hostname:"atlascopco.com"
product:"RabbitMQ" hostname:"atlascopco.com"
product:"Kafka" hostname:"atlascopco.com"

# Web Servers & App Frameworks
product:"Apache httpd" hostname:"atlascopco.com"
product:"nginx" hostname:"atlascopco.com"
product:"Microsoft IIS" hostname:"atlascopco.com"
product:"Tomcat" hostname:"atlascopco.com"
product:"JBoss" hostname:"atlascopco.com"

# Industrial/OT Systems (CRITICAL for Atlas Copco)
category:industrial hostname:"atlascopco.com"
product:"Siemens" hostname:"atlascopco.com"
product:"Schneider" hostname:"atlascopco.com"
product:"Rockwell" hostname:"atlascopco.com"

# Cloud & Load Balancers
product:"Amazon ELB" hostname:"atlascopco.com"
product:"Azure Application Gateway" hostname:"atlascopco.com"
```

### ? What to Note/Record
- **Host Intelligence:**
  - IP address
  - Hostname
  - ASN/ISP
  - Country

- **Open Services:**
  - Ports
  - Service name
  - Product version

- **High-Value Assets:**
  - VPN gateways
  - Admin panels
  - DevOps tools
  - Monitoring dashboards

- **Risk Indicators:**
  - No authentication banners
  - Old product versions
  - Management ports exposed
  - Industrial/OT exposure

### ? Example Observation (Report Style)
Shodan analysis identified multiple externally exposed services associated with the target domain, including web services, infrastructure components, and enterprise tooling. High-value assets such as management interfaces and monitoring platforms were documented for further validation.

### ? Output (Bug Bounty Notes)
- Shodan queries executed
- Hosts cataloged
- Products identified
- Exposure level tagged
- Passive-only intelligence gathered

**? STEP 8 COMPLETE**  
*Internet-facing visibility achieved. No scanning performed. Professional recon depth.*

**? Pro Red-Team Insight:** If Google shows what exists, Shodan shows what is alive.

---

## ? PASSIVE RECON - STEP 9: CENSYS SEARCH & INTERNET EXPOSURE ANALYSIS (DEEP)

### ? Objective
Leverage Censys indexed internet-wide data to identify internet-facing hosts, certificates, services, cloud assets, VPNs, DevOps tools, monitoring stacks, and industrial systems.

### ? Tools Used
- Censys Search (web)
- Censys CLI (optional)

### ? Core Censys Searches (Target-Based)
```
# Certificate-Based Discovery
parsed.names: atlascopco.com
parsed.names: *.atlascopco.com
parsed.subject.organization: "Atlas Copco"

# Hostname & Domain Mapping
services.tls.certificates.leaf_data.names: atlascopco.com
services.tls.certificates.leaf_data.names: *.atlascopco.com

# Organization/ISP Discovery
autonomous_system.organization: "Atlas Copco"
organization: "Atlas Copco"

# Web Services & Open Ports
services.port: 443 AND parsed.names: atlascopco.com
services.port: 80 AND parsed.names: atlascopco.com
services.port: 8080 OR services.port: 8443 AND parsed.names: atlascopco.com

# VPN & Remote Access
services.software.product: "FortiGate" AND parsed.names: atlascopco.com
services.software.product: "Pulse Secure" AND parsed.names: atlascopco.com
services.software.product: "Cisco ASA" AND parsed.names: atlascopco.com
services.software.product: "GlobalProtect" AND parsed.names: atlascopco.com

# DevOps/Management Interfaces
services.software.product: "Jenkins" AND parsed.names: atlascopco.com
services.software.product: "Docker" AND parsed.names: atlascopco.com
services.port: 2375 AND parsed.names: atlascopco.com
services.software.product: "Kubernetes" AND parsed.names: atlascopco.com
services.port: 10250 AND parsed.names: atlascopco.com

# Monitoring/Logging Platforms
services.software.product: "Splunk" AND parsed.names: atlascopco.com
services.software.product: "Kibana" AND parsed.names: atlascopco.com
services.software.product: "Elasticsearch" AND parsed.names: atlascopco.com
services.http.response.body: "Datadog" AND parsed.names: atlascopco.com

# Databases & Message Queues
services.software.product: "MySQL" AND parsed.names: atlascopco.com
services.software.product: "PostgreSQL" AND parsed.names: atlascopco.com
services.software.product: "MongoDB" AND parsed.names: atlascopco.com
services.software.product: "Redis" AND parsed.names: atlascopco.com
services.software.product: "RabbitMQ" AND parsed.names: atlascopco.com
services.software.product: "Kafka" AND parsed.names: atlascopco.com

# Web Servers & App Platforms
services.software.product: "nginx" AND parsed.names: atlascopco.com
services.software.product: "Apache httpd" AND parsed.names: atlascopco.com
services.software.product: "Microsoft IIS" AND parsed.names: atlascopco.com
services.software.product: "Tomcat" AND parsed.names: atlascopco.com
services.software.product: "JBoss" AND parsed.names: atlascopco.com

# Industrial/OT/IoT Systems (CRITICAL for Atlas Copco)
services.software.product: "Siemens" AND parsed.names: atlascopco.com
services.software.product: "Schneider" AND parsed.names: atlascopco.com
services.software.product: "Rockwell" AND parsed.names: atlascopco.com
labels: industrial AND parsed.names: atlascopco.com
```

### ? What to Note/Record
- **Host Details:**
  - IP address
  - Hostname
  - ASN/ISP
  - Country

- **Services & Products:**
  - Open ports
  - Service names
  - Product & version

- **High-Value Assets:**
  - VPNs
  - Admin interfaces
  - DevOps tools
  - Monitoring dashboards
  - OT systems

- **Risk Indicators:**
  - No authentication
  - Old versions
  - Management ports exposed
  - Industrial/OT exposure

### ? Example Observation (Report Style)
Censys analysis identified multiple internet-facing hosts presenting certificates associated with the target domain. Exposed services include web applications, enterprise tooling, and infrastructure components, which have been documented for further validation.

### ? Output (Bug Bounty Notes)
- Censys queries executed
- Hosts cataloged
- Products identified
- Exposure classified
- Passive-only intelligence collected

**? STEP 9 COMPLETE**  
*Enterprise-grade visibility achieved. No scanning performed. Deep recon coverage.*

**? Pro Insight:** Shodan shows what is open. Censys shows what is trusted.

---

## ? PASSIVE RECON - STEP 10: ZOOMEYE SEARCH & INTERNET EXPOSURE ANALYSIS (DEEP)

### ? Objective
Leverage ZoomEye's internet-wide scanning data to identify externally exposed hosts, services, DevOps tools, VPNs, monitoring platforms, databases, industrial/OT systems, and legacy assets.

### ? Tools Used
- ZoomEye Web Search
- ZoomEye Dork Syntax

### ? Core ZoomEye Searches (Target-Based)
```
# Domain & Hostname Discovery
hostname:atlascopco.com
hostname:.atlascopco.com
ssl.cert.subject.cn:atlascopco.com
ssl.cert.subject.cn:*.atlascopco.com

# Organization/Company Mapping
org:"Atlas Copco"

# Open Ports & Web Services
port:80 hostname:atlascopco.com
port:443 hostname:atlascopco.com
port:8080 hostname:atlascopco.com
port:8443 hostname:atlascopco.com

# VPN & Remote Access Infrastructure
app:"FortiGate" hostname:atlascopco.com
app:"Pulse Secure" hostname:atlascopco.com
app:"Cisco ASA" hostname:atlascopco.com
app:"GlobalProtect" hostname:atlascopco.com

# DevOps/Admin/Management Tools
app:"Jenkins" hostname:atlascopco.com
app:"Docker" hostname:atlascopco.com
port:2375 hostname:atlascopco.com
app:"Kubernetes" hostname:atlascopco.com
port:10250 hostname:atlascopco.com

# Monitoring & Logging Platforms
app:"Splunk" hostname:atlascopco.com
app:"Kibana" hostname:atlascopco.com
app:"Elasticsearch" hostname:atlascopco.com
title:"Datadog" hostname:atlascopco.com

# Databases & Message Brokers
app:"MySQL" hostname:atlascopco.com
app:"PostgreSQL" hostname:atlascopco.com
app:"MongoDB" hostname:atlascopco.com
app:"Redis" hostname:atlascopco.com
app:"RabbitMQ" hostname:atlascopco.com
app:"Kafka" hostname:atlascopco.com

# Web Servers & App Platforms
app:"Apache" hostname:atlascopco.com
app:"nginx" hostname:atlascopco.com
app:"Microsoft IIS" hostname:atlascopco.com
app:"Tomcat" hostname:atlascopco.com
app:"JBoss" hostname:atlascopco.com

# Industrial/OT/IoT Exposure (VERY IMPORTANT)
device:"PLC" hostname:atlascopco.com
app:"Siemens" hostname:atlascopco.com
app:"Schneider" hostname:atlascopco.com
app:"Rockwell" hostname:atlascopco.com
category:industrial hostname:atlascopco.com
```

### ? What to Note/Record
- **Host Information:**
  - IP address
  - Hostname
  - ASN/ISP
  - Country

- **Services & Products:**
  - Open ports
  - Service banners
  - Product name & version

- **High-Value Targets:**
  - VPN gateways
  - Admin panels
  - DevOps tools
  - Monitoring dashboards
  - OT/industrial systems

- **Risk Indicators:**
  - Management ports exposed
  - Old product versions
  - No authentication banners
  - Industrial system exposure

### ? Example Observation (Report Style)
ZoomEye analysis identified multiple externally exposed hosts associated with the target organization, including web services, enterprise tooling, and infrastructure components. High-value assets were documented for further validation.

### ? Output (Bug Bounty Notes)
- ZoomEye dorks executed
- Hosts cataloged
- Products identified
- Exposure severity tagged
- Passive-only intelligence collected

**? STEP 10 COMPLETE**  
*Global visibility achieved. No active scanning. Enterprise-grade recon depth.*

**? Elite Recon Insight:** Shodan = exposure, Censys = trust, ZoomEye = forgotten assets.

---

## ? PASSIVE & SEMI-ACTIVE RECON - STEP 11: SUBDOMAIN ENUMERATION (DEEP COVERAGE)

### ? Objective
Enumerate all possible subdomains to uncover hidden applications, internal tools exposed to internet, legacy/forgotten systems, environment leaks, and third-party SaaS integrations.

### ? Tools Used
- amass
- subfinder
- assetfinder
- chaos (ProjectDiscovery)
- findomain
- waybackurls
- httpx (live verification)

### ? 1. Passive Subdomain Enumeration (Foundation)
```bash
# Amass (Passive Only)
amass enum -passive -d atlascopco.com -o amass.txt

# Subfinder
subfinder -d atlascopco.com -all -recursive -o subfinder.txt

# Assetfinder
assetfinder --subs-only atlascopco.com > assetfinder.txt

# Findomain
findomain -t atlascopco.com -u findomain.txt

# Chaos (API-based)
chaos -d atlascopco.com -o chaos.txt
```

### ? 2. Combine & Deduplicate
```bash
cat amass.txt subfinder.txt assetfinder.txt findomain.txt chaos.txt | sort -u > all_subdomains.txt
```

### ? 3. Live Subdomain Verification (Critical)
```bash
# Check HTTP/HTTPS Reachability
httpx -l all_subdomains.txt -silent -status-code -title -tech-detect -o live_subdomains.txt

# Filter Interesting Responses
grep -E "200|401|403|500" live_subdomains.txt
```

### ? 4. Environment-Based Filtering (Gold Mine)
```bash
grep -Ei "dev|test|stage|staging|uat|qa|sandbox|internal|corp|admin" all_subdomains.txt
```

### ? 5. Historical Subdomains (Wayback Power)
```bash
# WaybackURLs
waybackurls atlascopco.com > wayback.txt

# Extract Subdomains
cat wayback.txt | unfurl domains | sort -u > wayback_subdomains.txt

# Merge with Current Recon
cat all_subdomains.txt wayback_subdomains.txt | sort -u > full_scope_subdomains.txt
```

### ? 6. Check Which Historical Hosts Are Still Alive
```bash
httpx -l full_scope_subdomains.txt -silent -o full_live_subdomains.txt
```

### ? 7. Cloud & Third-Party Subdomain Patterns
```bash
grep -Ei "aws|azure|gcp|s3|blob|cloudfront|heroku|firebase|fastly" full_scope_subdomains.txt
```

### ? What to Note/Document
- **Per Subdomain:**
  - URL
  - Status code
  - Page title
  - Tech stack
  - Redirect behavior

- **High-Risk Indicators:**
  - Admin/internal naming
  - Old environments
  - Login portals
  - APIs without auth
  - 403 bypass candidates

### ? Priority Targets
| Type | Reason |
|------|--------|
| dev/test | Weak security |
| admin | Privileged access |
| api | Data exposure |
| old apps | Unpatched vulnerabilities |

### ? Example Recon Finding (Report Style)
Subdomain enumeration identified multiple active and historical hosts, including development and legacy environments. Several hosts were live and accessible, representing an expanded attack surface requiring further security validation.

**? Professional Recon Rule:** Subdomain count ≠ success. Live + forgotten = critical bugs.

**? STEP 11 COMPLETE**  
*You now have: Current subdomains, Historical subdomains, Live attack surface, Environment classification.*

---

## ? PASSIVE RECON - STEP 12: ARCHIVAL DATA ANALYSIS (Wayback/Historical Intelligence)

### ? Objective
Leverage historical snapshots to uncover forgotten login panels, deprecated APIs still reachable, old directory structures, previously exposed sensitive files, and staging/dev assets removed from current site but still live.

### ? Tools Used
- web.archive.org (Wayback Machine)
- archive.today
- waybackurls

### ? 1. Wayback Machine (Manual Intelligence)
- **URL:** https://web.archive.org/cite/https://www.atlascopco.com/
- **Focus on:**
  - Early versions
  - Major redesign periods
  - Migration years (CMS/cloud shifts)
- **What to Manually Inspect:**
  - `/login`, `/admin`, `/portal`, `/intranet`
  - `/api`, `/old`, `/backup`, `/beta`

### ? 2. WaybackURLs (Automated Extraction)
```bash
waybackurls atlascopco.com > wayback_raw.txt
```

### ? 3. Extract High-Risk File Types
```bash
cat wayback_raw.txt | grep -Ei "\.(log|bak|backup|old|zip|tar|gz|sql|env|yaml|yml|json)" > sensitive_files.txt
```

### ? 4. Identify Old Login & Admin Panels
```bash
cat wayback_raw.txt | grep -Ei "login|signin|admin|auth|portal|dashboard" > auth_endpoints.txt
```

### ? 5. Deprecated API Endpoint Discovery
```bash
cat wayback_raw.txt | grep -Ei "/api|/v1|/v2|/rest|/graphql" > api_endpoints.txt
```

### ? 6. Extract Directory Structure Intelligence
```bash
cat wayback_raw.txt | unfurl paths | sort -u > directory_map.txt
```

### ? 7. Staging/Legacy Environment Detection
```bash
cat wayback_raw.txt | grep -Ei "dev|test|stage|staging|uat|old|legacy|beta" > legacy_envs.txt
```

### ? 8. archive.today (Content That Wayback Misses)
- **URL:** https://archive.today/https://www.atlascopco.com/

### ? What to Note/Document
- **Old Pages:**
  - Login panels
  - Admin dashboards
  - Internal portals

- **Deprecated APIs:**
  - Versioned endpoints
  - Unauthenticated routes
  - Old parameter formats

- **File Structure Disclosure:**
  - `/assets/`, `/static/`, `/uploads/`, `/config/`
  - Helps in LFI, path traversal, file upload abuse

### ? High-Value Indicators
| Indicator | Why It Matters |
|-----------|----------------|
| Old auth pages | Weak security |
| Deprecated APIs | No modern protections |
| Legacy folders | Forgotten exposure |
| Backup files | Direct secrets |

### ? Example Recon Finding (Report Style)
Analysis of archival data revealed multiple historical endpoints including deprecated API routes, legacy directory structures, and previously accessible authentication panels. These findings indicate potential residual exposure requiring further validation.

**? Professional Recon Insight:** Current site shows intent. Archive shows mistakes.

**? ARCHIVAL DATA RECON COMPLETE**  
*You now have: Historical endpoints, Deprecated APIs, Legacy structures, High-confidence recon leads.*

---

## ? PASSIVE RECON - STEP 13: EMAIL ADDRESSES & BREACH INTELLIGENCE

### ? Objective
Identify email addresses associated with the target organization and any historical breaches or leaks to uncover employee emails, exposed credentials, phishing targets, and third-party exposure.

### ? Tools & Sources Used
- Have I Been Pwned (https://haveibeenpwned.com)
- Dehashed (https://www.dehashed.com)
- LeakLookup/Snusbase
- Hunter.io/Snov.io/VoilaNorbert
- Google dorks for @domain.com patterns

### ? 1. Email Discovery from Domain
```bash
# Standard Pattern Search
"@atlascopco.com"

# Google Dorks Examples
site:linkedin.com "@atlascopco.com"
site:github.com "@atlascopco.com"
site:pastebin.com "@atlascopco.com"
```

### ? 2. Breach Database Lookup
- **Have I Been Pwned:** https://haveibeenpwned.com/unifiedsearch/atlascopco.com
- **Dehashed/Snusbase:** `domain:atlascopco.com`

### ? 3. Email Pattern Enumeration
Common patterns to test:
- `first.last@atlascopco.com`
- `f.last@atlascopco.com`
- `firstl@atlascopco.com`
- `first_last@atlascopco.com`

### ? 4. Role-Based/Functional Accounts (High-Value)
- `admin@atlascopco.com`
- `it-support@atlascopco.com`
- `ceo@atlascopco.com`

### ? 5. Social Media & Paste Exposure
```bash
# GitHub/GitLab/Bitbucket
org:atlascopco.com

# Paste Sites
site:pastebin.com "@atlascopco.com"
site:ghostbin.com "@atlascopco.com"
```

### ? What to Note/Document
- **Per Email:**
  - Address
  - Source (LinkedIn, GitHub, breach, paste site)
  - Role (if identifiable)
  - Breach status/date
  - Exposure severity

### ? High-Value Indicators
| Type | Risk |
|------|------|
| CEO/C-Level emails | Spear-phishing targets |
| Admin/IT emails | Potential internal access |
| Leaked/breached emails | Password reuse, sensitive info |
| Role-based emails | High-value for privilege escalation |

### ? Example Recon Finding (Report Style)
Email intelligence collection revealed multiple employee and role-based addresses at atlascopco.com. Several addresses were found in historical breaches (Adobe, LinkedIn, Dropbox), indicating a potential risk for credential reuse or phishing attacks. High-value targets include executive and IT support emails.

**? Professional Recon Insight:** Emails + breaches = 80% of social engineering power. Always combine with subdomain & archival recon.

**? STEP 13 COMPLETE**  
*You now have: Verified employee emails, Role-based addresses, Historical breaches & leaks, High-priority social engineering targets.*

---

## ? RECONNAISSANCE COMPLETION CHECKLIST

### ✅ Passive Recon Deliverables
1. Domain ownership & registrar intelligence
2. DNS records & email security configuration
3. ASN & netblock mapping
4. Certificate transparency log findings
5. Technology stack fingerprinting
6. Google dork discoveries
7. GitHub code & secret leaks
8. Shodan/Censys/ZoomEye exposed assets
9. Comprehensive subdomain list (current + historical)
10. Archived endpoint & file intelligence
11. Email addresses & breach data

### ? Next Phase Preparation
- Organize findings by severity and attack surface
- Prioritize targets based on:
  - Exposure level
  - Authentication requirements
  - Technology vulnerabilities
  - Business criticality
- Prepare for active reconnaissance (if permitted by scope)

---

**? PROFESSIONAL RECONNAISSANCE COMPLETE**  
*All intelligence gathered without target interaction. Ready for analysis and validation phases.*

---

*Document Version: 1.0 | Methodology: Comprehensive Passive Recon | Use: Bug Bounty/Red Team Engagements*
