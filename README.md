Python Packet Analyzer

A lightweight CLI tool to capture and analyze network traffic in real-time.
Features

    Parses Ethernet, IP, TCP, UDP, and HTTP headers.
    Detects potential port scans via SYN flood thresholding.
    Supports interface selection.

Installation

Step 1: Download Npcap 

Go to this link: https://nmap.org/npcap  
Click the Download Latest Stable Release button. On the installation options screen, look for a checkbox that says:
"Install Npcap in WinPcap API-compatible Mode" 
Check that box. (If you don't, Scapy won't be able to see it). 

Step 2: pip install -r requirements.txt

 
Usage 

# Linux/Mac (Requires sudo)
sudo python3 analyzer.py -i eth0

# Windows (Run as Admin)
python analyzer.py

