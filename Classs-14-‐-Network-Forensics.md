# Capturing traffic

## Network Traffic

* A large volume of data is typically transmitted over any network.
* Network traffic analysis can reveal lateral movement, C2, and more.
* Network forensics can be performed only if the network is monitored.

## Traffic Data Sources

* Full packet capture
  * Data captured by network security devices
* Logs
  * Can be obtained from host and network devices
* NetFlow
  * A network protocol for collecting IP information

## Tcpdump

![Tcpdump](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Tcpdump.png)

* Tcpdump is an efficient tool for network capture.
* It is installed by default on most servers and network equipment.
* It can be used for live capture or to save .pcap files.

## Tcpdump Filters

* -i [interface]  -  Interface on which to listen
* -c [packets]  -  Packets to capture
* -v  -  Verbose output
* host [host]  -  Host to filter (both src and dst)
* tcp port [port]  -  Which protocol and port to filter (src and dst)
* and / or  -  Used to create complex rules

## Capture Utilities

![Capture Utilities](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Capture%20Utilities.png)

* Some network devices have logging and capture functionality.
* These options are especially useful in routers.
* Packet capture can also be configured to start automatically when triggered.

# Proxy servers

## Proxy Server Basics

* Proxy servers can be used as protection mechanisms.
* In some cases, they can cache data for faster service.
* They can also be used to inspect traffic.
* Proxy servers are commonly used to investigate requests from clients.

## Burp Proxy

![Burp Proxy](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Burp%20Proxy.png)

* Burp Proxy is a proxy often used for investigations.
* It is more widely used in the malware analysis (MA) and penetration testing (PT) fields.

## Fiddler Web Debugger Proxy

* A popular web debugging proxy that can be used to inspect, log, and alter HTTP/HTTPS traffic between a client and a web server

## Fiddler Proxy

![Fiddler Proxy](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Fiddler%20Proxy.png)

* Fiddler provides insight into headers, cookies, and the cache.
* Fiddler supports traffic recording and playback, request composition and session manipulation.
* Fiddler can be used for troubleshooting as well as security and performance testing.

# Analysis methodology

## IDS Inspection

![IDS Inspection](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/IDS%20Inspection.png)

* The best place to start a network investigation is by inspecting the intrusion detection system (IDS).
* IDS rules can help narrow the scope of the investigation.

## Tcpreplay

* Used to replay previously captured traffic
* Can replay traffic captured in an environment that does not include an IDS

## Wireshark Statistics

![Wireshark Statistics](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Wireshark%20Statistics.png)

* From a forensics point of view, Wireshark can present lots of useless content.
* It’s best to check some of the statistics presented in Wireshark before starting a thorough investigation of the data.

## Useful Wireshark Features

* Display filter expressions
  * In Wireshark, filters are powerful tools that can be used to enhance searches.
* Stream inspection
  * Wireshark enables data stream inspection instead of packet-by-packet inspection, which may result in missed data.
* Object export
  * Depending on the location of the capture, Wireshark can export some objects.

## Abnormalities

![Abnormalities](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Abnormalities.png)

* Another action that may help an investigation is to search for abnormalities.
* An abnormality can be an unusual port or protocol.
* Unusually high levels of traffic from hosts may also be suspicious.

# Zeek NSM

## Zeek

* A framework used to parse, normalize, and correlate logs
* Zeek can read a .pcap file and extract useful security-related fields.

## Zeek Logs

![Zeek Logs](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Zeek%20Logs.png)

* Zeek can monitor traffic on its own or ingest .pcap files and parse them.
* It outputs log files in a structured format that includes predefined names.

## Setting up Zeek

![Setting up Zeek](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Setting%20up%20Zeek.png)

* Zeek can be installed using the default package manager.
* Its main module is the ZeekControl utility.
* To start using Zeek, run install and start.

## Generating Logs

![Generating Logs](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Generating%20Logs.png)

* While running, Zeek will create and save logs in /usr/local/zeek/logs/ current.
* Zeek can also parse .pcap files by running zeek –r [pcap]

## Zeek-Cut

![Zeek-Cut](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Zeek-Cut.png)

* Zeek logs have structures based on columns.
* Each column can be transferred to Zeek-Cut.
* The output can be filtered and searched using pipes.

## Isolating Data

![Isolating Data](https://github.com/Justin-Boyd/DFIR-Class/blob/main/Images/Isolating%20Data.png)

* Pipes can help with performing advanced searches.
* Advanced searches in Zeek can quickly identify traffic abnormalities.

# Investigation flow

1. Check for malware signatures.
2. Identify traffic abnormalities.
3. Identify key stations.
4. Filter by IOCs and gathered data.
5. Analyze the protocol data.