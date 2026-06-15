# 📝 DNS & Reconnaissance Complete Notes

```markdown
# ============================================
# DNS RECONNAISSANCE & ZONE TRANSFER NOTES
# ============================================
# Author: Security Researcher
# Date: 2026-06-15
# Purpose: Complete reference for DNS enumeration
# ============================================

## 📚 TABLE OF CONTENTS
## 1. DNS Basics
## 2. DNS Record Types
## 3. DNS Reconnaissance Tools
## 4. Zone Transfer (AXFR)
## 5. BIND Server Version Detection
## 6. Internal Zones
## 7. Automation Scripts
## 8. Cheat Sheet
## 9. Common Mistakes
## 10. Practice Commands

# ============================================
# 1. DNS BASICS
# ============================================

## What is DNS?
# Domain Name System - Translates domain names to IP addresses
# Like a phonebook for the internet

## DNS Hierarchy
# Root (.) 
#   └── .com, .org, .net (TLD)
#        └── example.com (Domain)
#             └── www.example.com (Subdomain)

## DNS Server Types
# 1. Recursive Resolver - Answers for clients
# 2. Root Nameserver - Points to TLD servers
# 3. TLD Nameserver - Points to domain servers
# 4. Authoritative Nameserver - Has actual records

## DNS Ports
# UDP 53 - Regular queries
# TCP 53 - Zone transfers (AXFR)

# ============================================
# 2. DNS RECORD TYPES
# ============================================

## Common Record Types

# A Record - IPv4 address
# example.com. 3600 IN A 192.168.1.1

# AAAA Record - IPv6 address
# example.com. 3600 IN AAAA 2001:db8::1

# CNAME Record - Alias (Canonical Name)
# www.example.com. 3600 IN CNAME example.com.

# MX Record - Mail Exchange
# example.com. 3600 IN MX 10 mail.example.com.

# NS Record - Nameserver
# example.com. 3600 IN NS ns1.example.com.

# TXT Record - Text information
# example.com. 3600 IN TXT "v=spf1 include:_spf.google.com ~all"

# SOA Record - Start of Authority
# Contains admin email, serial number, refresh times

# PTR Record - Reverse DNS (IP to domain)
# 1.168.192.in-addr.arpa. 3600 IN PTR example.com.

# SRV Record - Service location
# _service._proto.example.com. SRV 10 60 5060 sipserver.example.com.

# ============================================
# 3. DNS RECONNAISSANCE TOOLS
# ============================================

## DIG (Domain Information Groper) - Most Powerful

# Basic queries
dig example.com                    # Default A record
dig example.com A                  # Explicit A record
dig example.com AAAA               # IPv6 address
dig example.com MX                 # Mail servers
dig example.com NS                 # Nameservers
dig example.com TXT                # Text records
dig example.com SOA                # Start of Authority
dig example.com CNAME              # Canonical name

# Advanced dig options
dig +short example.com             # Short output only
dig +trace example.com             # Trace delegation path
dig +noall +answer example.com     # Only answer section
dig +nocmd +noall +answer +stats   # Answer with stats
dig @8.8.8.8 example.com           # Query specific server
dig -x 8.8.8.8                     # Reverse lookup

# Batch queries
dig -f domains.txt                 # Query multiple domains from file

## NSLOOKUP (Windows/Linux)

# Interactive mode
nslookup
> server 8.8.8.8
> set type=MX
> example.com
> exit

# Non-interactive
nslookup -type=MX example.com
nslookup -type=NS example.com 8.8.8.8
nslookup -type=SOA example.com

## HOST Command (Simple)

host example.com                   # A record
host -t MX example.com             # MX records
host -t NS example.com             # NS records
host -t TXT example.com            # TXT records
host -a example.com                # All records
host -l example.com ns1.example.com # Zone transfer
host -v -t AXFR example.com ns1.example.com # Verbose zone transfer

## NMAP DNS Scripts

# DNS enumeration scripts
nmap --script dns-brute -p 53 example.com
nmap --script dns-zone-transfer -p 53 example.com
nmap --script dns-nsid -p 53 example.com
nmap --script dns-recursion -p 53 example.com
nmap --script dns-cache-snoop -p 53 example.com

# Scan for open DNS servers
nmap -p 53 --open 192.168.1.0/24

## DNSRECON (Specialized Tool)

# Basic enumeration
dnsrecon -d example.com
dnsrecon -d example.com -t axfr
dnsrecon -d example.com -t brt
dnsrecon -d example.com -t srv
dnsrecon -d example.com -t goo
dnsrecon -d example.com -t std

# Output formats
dnsrecon -d example.com -x output.xml
dnsrecon -d example.com -j output.json
dnsrecon -d example.com -c output.csv

## DNSENUM (DNS Enumeration)

dnsenum example.com
dnsenum -f subdomains.txt example.com
dnsenum -o output.xml example.com

## FIERCE DNS (DNS Recon)

fierce --domain example.com
fierce --domain example.com --dns-servers 8.8.8.8
fierce --domain example.com --subdomains subdomains.txt

# ============================================
# 4. ZONE TRANSFER (AXFR)
# ============================================

## What is Zone Transfer?
# Replication of DNS database between primary and secondary servers
# Misconfiguration allows ANYONE to request all records

## Zone Transfer Commands

# DIG AXFR
dig axfr @ns1.target.com target.com
dig axfr @target.com target.com
dig axfr @192.168.1.1 target.com

# HOST AXFR
host -l target.com ns1.target.com
host -v -t AXFR target.com ns1.target.com

# NSLOOKUP AXFR
nslookup
> server ns1.target.com
> ls -d target.com
> exit

# One-liner zone transfer test
for ns in $(dig +short NS target.com); do
    dig axfr @$ns target.com +short && echo "VULNERABLE: $ns"
done

# Python zone transfer
python3 -c "
import dns.query
import dns.zone
zone = dns.zone.from_xfr(dns.query.xfr('ns1.target.com', 'target.com'))
for name, node in zone.nodes.items():
    print(name)
"

## What to Look For in Zone Transfer Results

# External records
www.target.com.    3600 IN A 203.0.113.10
mail.target.com.   3600 IN A 203.0.113.20
ftp.target.com.    3600 IN A 203.0.113.30

# Internal records (hidden infrastructure)
internal.target.com. 3600 IN A 10.0.0.5
vpn.target.com.     3600 IN A 10.0.0.10
db.target.com.      3600 IN A 10.0.0.20
admin.target.com.   3600 IN A 10.0.0.100

# TXT records with flags/keys
key.target.com.     3600 IN TXT "flag{zone_transfer_success}"
secret.target.com.  3600 IN TXT "key{internal_dns_leak}"

## Common Zone Names to Test
# int
# internal
# corp
# local
# lan
# private
# dmz
# management

# ============================================
# 5. BIND SERVER VERSION DETECTION
# ============================================

## What is BIND?
# Berkeley Internet Name Domain
# Most popular DNS server software
# Open-source reference implementation

## CHAOS Class Queries
# Special DNS class for server information (Class CH)
# Queries version.bind to get BIND version

## Version Detection Commands

# DIG CHAOS query
dig @ns.target.com version.bind CH TXT
dig @ns.target.com version.bind chaos txt
dig @target.com version.bind CH TXT

# Alternative CHAOS queries
dig @target.com version.server CH TXT
dig @target.com hostname.bind CH TXT
dig @target.com id.server CH TXT
dig @target.com authors.bind CH TXT

# NSLOOKUP CHAOS
nslookup
> server target.com
> set class=chaos
> set type=txt
> version.bind

# NMAP version detection
nmap -sU -p 53 --script dns-nsid target.com
nmap -sV -p 53 target.com

# Expected output format
# version.bind. 0 CH TXT "9.16.1"
# version.bind. 0 CH TXT "9.11.3-1ubuntu1"

## Hidden/Disabled Versions
# Administrators can hide version in named.conf:
# options {
#     version "none";
#     # OR
#     version "Unknown";
# };

## BIND Version to Security Mapping

# Version 4.x - Ancient, extremely vulnerable
# Version 8.x - End of life, many vulnerabilities
# Version 9.1-9.5 - Old, vulnerable
# Version 9.6-9.10 - Modern but unpatched issues
# Version 9.11+ - Recent, fewer vulnerabilities
# Version 9.16+ - Current, actively maintained

# ============================================
# 6. INTERNAL ZONES
# ============================================

## What are Internal Zones?
# Separate DNS zones for internal network infrastructure
# Usually not resolvable from public internet
# Can be exposed if nameserver misconfigured

## Internal Zone Names
# int - Internal (common in CTF)
# internal
# corp - Corporate
# lan - Local Area Network
# dmz - Demilitarized Zone
# mgmt - Management
# prod - Production
# dev - Development
# staging

## Querying Internal Zones

# Basic internal zone transfer
dig axfr @z.hackycorp.com int
dig axfr @ns.target.com internal
dig axfr @dns.corp.com corp

# Using host
host -l int z.hackycorp.com
host -l internal ns.target.com

## What Internal Zones Reveal

# Internal IP addresses (10.x.x.x, 172.16.x.x, 192.168.x.x)
# Internal service names
# Admin interfaces
# Database servers
# Development environments
# Hidden flags/keys

# Example internal zone output:
# int.                    3600 IN SOA z.hackycorp.com. ...
# int.                    3600 IN NS  z.hackycorp.com.
# web.int.                3600 IN A   10.0.0.10
# db.int.                 3600 IN A   10.0.0.20
# admin.int.              3600 IN A   10.0.0.100
# key.int.                3600 IN TXT "flag{internal_zone_key}"

# ============================================
# 7. AUTOMATION SCRIPTS
# ============================================

## Complete DNS Recon Script

```bash
#!/bin/bash
# dns_recon.sh - Complete DNS reconnaissance

DOMAIN=$1
OUTPUT_DIR="dns_recon_$DOMAIN"

mkdir -p $OUTPUT_DIR

echo "[*] Starting DNS recon for $DOMAIN"

# 1. Get nameservers
echo "[*] Finding nameservers..."
dig +short NS $DOMAIN > $OUTPUT_DIR/nameservers.txt

# 2. Test zone transfer on all nameservers
echo "[*] Testing zone transfers..."
while read ns; do
    echo "Testing $ns..."
    dig axfr @$ns $DOMAIN > $OUTPUT_DIR/axfr_$ns.txt
    if [ -s $OUTPUT_DIR/axfr_$ns.txt ]; then
        echo "[+] Zone transfer succeeded on $ns"
    fi
done < $OUTPUT_DIR/nameservers.txt

# 3. Get all record types
echo "[*] Gathering DNS records..."
for type in A AAAA MX NS TXT SOA CNAME PTR; do
    dig +short $DOMAIN $type > $OUTPUT_DIR/${type}_records.txt
done

# 4. Check BIND version
echo "[*] Checking BIND version..."
for ns in $(cat $OUTPUT_DIR/nameservers.txt); do
    dig @$ns version.bind CH TXT +short >> $OUTPUT_DIR/bind_versions.txt
done

# 5. Test internal zones
echo "[*] Testing internal zones..."
for zone in int internal corp local lan; do
    for ns in $(cat $OUTPUT_DIR/nameservers.txt); do
        dig axfr @$ns $zone > $OUTPUT_DIR/axfr_${zone}.txt 2>/dev/null
        if [ -s $OUTPUT_DIR/axfr_${zone}.txt ]; then
            echo "[+] Zone transfer succeeded for $zone on $ns"
        fi
    done
done

echo "[*] Recon complete. Results in $OUTPUT_DIR/"
```

## Zone Transfer Scanner (Multi-threaded)

```python
#!/usr/bin/env python3
# zone_transfer_scanner.py

import dns.query
import dns.zone
import dns.resolver
from concurrent.futures import ThreadPoolExecutor

def test_zone_transfer(domain, nameserver, zone=None):
    if zone is None:
        zone = domain
    try:
        zone_obj = dns.zone.from_xfr(dns.query.xfr(nameserver, zone))
        print(f"[+] SUCCESS: {zone} from {nameserver}")
        for name, node in zone_obj.nodes.items():
            print(f"    {name}.{zone}")
        return True
    except Exception as e:
        print(f"[-] Failed: {zone} from {nameserver} - {e}")
        return False

def main():
    domain = input("Enter domain: ").strip()
    
    # Get nameservers
    ns_records = dns.resolver.resolve(domain, 'NS')
    nameservers = [str(ns).rstrip('.') for ns in ns_records]
    
    zones = [domain, 'int', 'internal', 'corp', 'local', 'lan']
    
    with ThreadPoolExecutor(max_workers=10) as executor:
        for ns in nameservers:
            for zone in zones:
                executor.submit(test_zone_transfer, domain, ns, zone)

if __name__ == "__main__":
    main()
```

## BIND Version Scanner

```python
#!/usr/bin/env python3
# bind_version_scanner.py

import socket
import dns.message
import dns.query
import dns.rdataclass
import dns.rdatatype

def get_bind_version(dns_server):
    query = dns.message.make_query('version.bind', dns.rdatatype.TXT, dns.rdataclass.CH)
    try:
        response = dns.query.udp(query, dns_server, timeout=5)
        for answer in response.answer:
            for item in answer.items:
                return str(item).strip('"')
    except:
        return None
    return None

def scan_dns_servers(ip_range):
    from ipaddress import ip_network
    results = {}
    
    for ip in ip_network(ip_range).hosts():
        ip_str = str(ip)
        version = get_bind_version(ip_str)
        if version:
            results[ip_str] = version
            print(f"[+] {ip_str}: {version}")
    
    return results

if __name__ == "__main__":
    # Single server
    version = get_bind_version('8.8.8.8')
    print(f"Version: {version}")
    
    # Range scan
    # scan_dns_servers('192.168.1.0/24')
```

# ============================================
# 8. CHEAT SHEET
# ============================================

## Quick Reference Commands

# DNS Lookup
dig example.com                    # A record
dig example.com MX                 # Mail servers
dig example.com NS                 # Nameservers
dig example.com TXT                # Text records

# Using specific DNS server
dig @8.8.8.8 example.com          # Use Google DNS
dig @1.1.1.1 example.com           # Use CloudFlare DNS

# Zone transfer
dig axfr @ns.target.com target.com
host -l target.com ns.target.com

# BIND version
dig @target.com version.bind CH TXT

# Internal zone
dig axfr @z.hackycorp.com int

# Subdomain enumeration
for sub in www mail ftp admin; do
    dig +short $sub.target.com
done

# Reverse DNS
dig -x 8.8.8.8
host 8.8.8.8

# Trace route through DNS
dig +trace example.com

# Massive brute force
dnsrecon -d target.com -t brt -D /usr/share/wordlists/dirb/common.txt

# ============================================
# 9. COMMON MISTAKES
# ============================================

## Mistake 1: Wrong target for zone transfer
# Wrong:
dig axfr @target.com target.com  # target.com might not be the nameserver

# Correct:
dig axfr @ns1.target.com target.com  # Use nameserver

## Mistake 2: Forgetting TCP for zone transfers
# Zone transfers use TCP port 53, not UDP
# Most tools handle this automatically (dig, host, nslookup)

## Mistake 3: Wrong DNS class for version query
# Wrong:
dig @target.com version.bind TXT  # Missing CHAOS class

# Correct:
dig @target.com version.bind CH TXT

## Mistake 4: Not following the "int" pattern
# After finding external zone (target.com), always try internal zones
# Test: int, internal, corp, local

## Mistake 5: Using HTTP/HTTPS URLs
# Wrong:
curl http://z.hackycorp.com
https://z.hackycorp.com

# Correct:
dig @z.hackycorp.com hackycorp.com AXFR

## Mistake 6: Not checking all nameservers
# Some nameservers may be vulnerable while others aren't
# Always test ALL nameservers found

## Mistake 7: Overlooking TXT records
# Flags/keys are often in TXT records, not just A records
# Always check TXT records from zone transfers

# ============================================
# 10. PRACTICE COMMANDS
# ============================================

## Scenario 1: CTF Challenge - External Zone

# Step 1: Find nameservers
dig +short NS hackycorp.com

# Step 2: Test zone transfer
dig axfr @z.hackycorp.com hackycorp.com

# Step 3: Find the flag in output (look for TXT records)

## Scenario 2: CTF Challenge - Internal Zone

# Step 1: After finding external zone, try internal zone
dig axfr @z.hackycorp.com int

# Step 2: Look for internal records and flags

## Scenario 3: Find DNS servers on network

# Step 1: Scan for open port 53
nmap -p 53 --open 192.168.1.0/24

# Step 2: Test each found server
for ip in $(nmap -p 53 --open 192.168.1.0/24 -oG | grep 53 | cut -d" " -f2); do
    echo "Testing $ip..."
    dig @$ip version.bind CH TXT
done

## Scenario 4: Complete external recon

# Step 1: Get all basic records
dig example.com ANY +noall +answer

# Step 2: Get nameservers
dig +short NS example.com

# Step 3: Trace delegation
dig +trace example.com

# Step 4: Try zone transfer on all nameservers
for ns in $(dig +short NS example.com); do
    dig axfr @$ns example.com
done

# Step 5: Check for BIND version
for ns in $(dig +short NS example.com); do
    dig @$ns version.bind CH TXT
done

## Scenario 5: Subdomain brute force

# Manual brute
for sub in $(cat /usr/share/wordlists/dirb/common.txt); do
    dig +short $sub.target.com
done

# Using dnsrecon
dnsrecon -d target.com -t brt -D /usr/share/wordlists/dirb/common.txt

# Using fierce
fierce --domain target.com --subdomains /usr/share/wordlists/dirb/common.txt

## Practice Targets for Learning

# Legitimate test targets (zone transfers disabled - for basic queries only)
dig @8.8.8.8 google.com         # Google DNS
dig @1.1.1.1 cloudflare.com      # CloudFlare DNS
dig @9.9.9.9 quad9.net           # Quad9 DNS

# Vulnerable test targets (for education)
# ISC has test domains for learning
dig @ns.isc.org isc.org

# ============================================
# 11. REAL-WORLD APPLICATION
# ============================================

## Step-by-Step Methodology

# Phase 1: Information Gathering
# 1. Identify target domain
# 2. Get all NS records
# 3. Get SOA record for authoritative server
# 4. Map all DNS servers

# Phase 2: Zone Transfer Testing
# 1. Attempt AXFR on each nameserver
# 2. Save successful transfers
# 3. Analyze records found
# 4. Document internal IPs, subdomains, service records

# Phase 3: Internal Zone Discovery
# 1. Test common internal zone names
# 2. Attempt transfers for each zone
# 3. Document internal infrastructure

# Phase 4: Version Detection
# 1. Query CHAOS class records
# 2. Identify BIND version if exposed
# 3. Check for known vulnerabilities

# Phase 5: Documentation
# 1. Save all successful transfers
# 2. Map network infrastructure
# 3. Identify potential entry points
# 4. Document findings

# ============================================
# 12. KEY TAKEAWAYS
# ============================================

## Important Concepts

# 1. DNS zone transfers (AXFR) reveal ALL DNS records
# 2. Nameservers (NS records) are the targets, not the domain
# 3. Internal zones exist (int, internal, corp, etc.)
# 4. BIND version queries use CHAOS class
# 5. TCP port 53 is for zone transfers, UDP for queries
# 6. Always check ALL nameservers
# 7. Flags are often in TXT records
# 8. Internal IPs (10.x, 172.16.x, 192.168.x) indicate internal infrastructure

## Tools Priority

# 1. dig - Most powerful and flexible
# 2. dnsrecon - Best for automation
# 3. nslookup - Good for interactive
# 4. host - Simple, quick checks
# 5. nmap - Network scanning integration

## Vulnerability Indicators

# - Successful AXFR response (any records returned)
# - BIND version exposed (CHAOS query works)
# - Multiple nameservers with different responses
# - Internal IPs in DNS records

## Security Best Practices (Defense)

# - Disable zone transfers (allow-transfer { none; };)
# - Hide BIND version (version "none";)
# - Split DNS: External vs Internal nameservers
# - Use TSIG for authenticated transfers
# - Restrict by IP for allowed transfers
# - Regular DNS audits

# ============================================
# 13. TROUBLESHOOTING GUIDE
# ============================================

## Issue: "Connection timed out"

# Solution 1: Server might be blocking UDP
# Try TCP mode
dig +tcp @ns.target.com target.com AXFR

# Solution 2: Check if port 53 is open
nmap -p 53 ns.target.com
nc -zv ns.target.com 53

## Issue: "Transfer failed/refused"

# Solution 1: Try different nameserver
# Not all nameservers allow transfers

# Solution 2: Try without domain
dig axfr @ns.target.com

# Solution 3: Try different zone
dig axfr @ns.target.com int

## Issue: No output from CHAOS query

# Solution: Server might have version hidden
# Try alternative queries
dig @target.com version.server CH TXT
dig @target.com hostname.bind CH TXT

## Issue: Zone transfer incomplete

# Solution: TCP might be blocked
# Use +tcp flag explicitly
dig +tcp axfr @ns.target.com target.com

## Issue: "NXDOMAIN" response

# Solution: Wrong domain or zone name
# Verify domain exists
dig target.com SOA

# ============================================
# 14. ADVANCED TECHNIQUES
# ============================================

## DNS Tunneling Detection

# Look for long TXT records encoding data
# Abnormal query volume to a single domain
# Base64-like content in TXT records

## DNS Cache Snooping

# Check if DNS server caches responses
dig @target.com www.google.com
# Then immediately query again
# If cached, time will be very low

## DNS Poisoning Detection

# Compare responses from multiple authoritative servers
# Check for inconsistent responses

## Reverse DNS Brute Force

# Scan entire IP ranges
for ip in {1..254}; do
    dig -x 192.168.1.$ip +short
done

# ============================================
# 15. NOTES FROM HACKYCORP CHALLENGE
# ============================================

## Specific to the "Recon 14" style challenges

# External zone (public)
TARGET: z.hackycorp.com
ZONE: hackycorp.com
COMMAND: dig axfr @z.hackycorp.com hackycorp.com

# Internal zone (int)
TARGET: z.hackycorp.com (same nameserver)
ZONE: int
COMMAND: dig axfr @z.hackycorp.com int

# Pattern to remember:
# If you find a nameserver (z.hackycorp.com), test BOTH:
# 1. The public domain (hackycorp.com)
# 2. Internal zones (int, internal, etc.)

# The internal key will be in the output of the second command!

# ============================================
# 16. QUICK REFERENCE CARD
# ============================================

# ┌─────────────────────────────────────────────────────────┐
# │ DIG                    │ ZONE TRANSFER                 │
# │ dig example.com        │ dig axfr @ns target.com       │
# │ dig MX example.com     │ host -l target.com ns         │
# │ dig NS example.com     │ nslookup > ls -d target.com   │
# ├────────────────────────┼───────────────────────────────┤
# │ BIND VERSION           │ INTERNAL ZONES                │
# │ dig @ns CH TXT version │ dig axfr @ns int              │
# │ dig @ns chaos txt      │ dig axfr @ns internal         │
# │ version.bind           │ dig axfr @ns corp             │
# ├────────────────────────┼───────────────────────────────┤
# │ NAMESPACE              │ RECORD TYPES                  │
# │ IN - Internet          │ A, AAAA, MX, NS, TXT          │
# │ CH - Chaos (BIND info) │ SOA, CNAME, PTR, SRV          │
# └────────────────────────┴───────────────────────────────┘

# ============================================
# 17. COMMAND MEMORY AID
# ============================================

# "Ask For X-Ray Records" - A F X R
# AXFR = Ask for X-Ray Full Records

# "Big Names Need Heavy Tools" - B I N D
# BIND = Berkeley Internet Name Domain

# "Can't Host All Zones" - C H A O S
# CHAOS = Can't Host All Other Systems (Old chaosnet)

# "Intelligence Network Tracker" - I N T
# INT = Internal Network Tracker zone

# ============================================
# END OF NOTES
# ============================================
# Practice these commands daily
# Bookmark for quick reference
# ============================================
```

