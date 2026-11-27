# InformationGathering
Information Gathering Techiques

# To perform information gathering techniques

# AIM:

To perform information gathering techniques using kali linux 

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:
Open terminal/browser and try execute necessary commands/use url to perform information gathering

## Pen Test Tools Categories:  

Following Categories of pen test tools are identified for information gathering:

Footprinting is a part of the reconnaissance process which is used for gathering possible information about a target computer system or network.
http://www.whois.com/whois website to get detailed information about a domain name information including its owner, its registrar, date of registration, expiry, name server, owner's contact information, etc.

## OUTPUT:


## Finding IP address:
ping command is available on Windows as well as on Linux OS. Following is the example to find out the IP address of facebook.com.
## Output
<img width="900" height="350" alt="Screenshot 2026-11-27 113805" src="https://github.com/user-attachments/assets/f0156f44-8563-4eb2-a7dc-e6fe89bbdfd3" />



## Finding Hosting Company
get further detail by using ip2location.com website.
## Output
<img width="1077" height="907" alt="Screenshot 2026-11-27 114619" src="https://github.com/user-attachments/assets/822e1b42-32b4-4a4c-82e8-a3d6a2c00ce7" />



## History of the website:
## output
https://web.archive.org/
<img width="1457" height="706" alt="image" src="https://github.com/user-attachments/assets/a57032ed-126e-47be-8cda-0be735f2e4ce" />


# Webserver Fingerprinting:

## Netcat:
sudo nc chatgpt.com 80 GET / HTTP/1.1 Host: chatgpt.com



## nmap:
###output


## Whatweb
### output


## httprint
### output




# Tracing the Location
TCP Traceroute:
sudo traceroute -T www.google.com
## output


## UDP Traceroute:
sudo traceroute -U www.google.com
## output



## ICMP Traceroute:
sudo traceroute  www.google.com
## output






## RESULT:
The information gathering techniques tools/procedure were  identified successfully
