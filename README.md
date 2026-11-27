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

<img width="1097" height="307" alt="image" src="https://github.com/user-attachments/assets/eebe675f-8717-4e36-a637-88119609aac6" />


## nmap:
nmap -sL chatgpt.com
### output
<img width="850" height="120" alt="image" src="https://github.com/user-attachments/assets/339b1595-f585-42bb-aa64-3ebeed4b4820" />


## Whatweb
whatweb chatgpt.com
### output
<img width="1253" height="175" alt="image" src="https://github.com/user-attachments/assets/6a70e1bb-c514-4990-b3fa-378fdae82514" />


## httprint
httprint -h https://chatgpt.com/ -s /usr/share/httprint/signatures.txt -P0 -t 30000
### output
<img width="566" height="248" alt="image" src="https://github.com/user-attachments/assets/e769aba0-1f83-4a8e-b4d0-8cf361e1febb" />


# Tracing the Location
TCP Traceroute:
sudo traceroute -T www.chatgpt.com
## output
<img width="640" height="247" alt="image" src="https://github.com/user-attachments/assets/54232291-e245-4c29-8e82-2622f524478d" />

## UDP Traceroute:
sudo traceroute -U www.google.com
## output
<img width="637" height="88" alt="image" src="https://github.com/user-attachments/assets/aefc5fc4-2af9-48dd-9879-f4f15636d874" />




## ICMP Traceroute:
sudo traceroute  www.google.com
## output
<img width="660" height="188" alt="image" src="https://github.com/user-attachments/assets/52c9a885-7832-4cfc-a388-9a71f52b5014" />




## RESULT:
The information gathering techniques tools/procedure were  identified successfully
