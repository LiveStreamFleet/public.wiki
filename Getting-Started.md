## Introduction

Live Stream Fleet Gateway (lsfgateway) is a command-based software designed to transport live UDP multicast or unicast streams over encrypted WebRTC data channels. This guide will help you get started with lsfgateway, covering the basic steps needed to configure and run the software.

## System Requirements

Before you begin, ensure that your system meets the following minimum requirements:

* **Operating System:** Linux (Ubuntu recommended) or macOS
* **Memory:** Depends on the number of WebRTC channels and sockets. For a typical config lsfgateway does not consume more than 50MB RAM. 
* **Network:** One IP/Ethernet network interface as a minimum. At least two network interfaces for segregation of trusted/untrusted networks if required.
* **Dependencies:** standard SSL libraries already installed by Linux or Mac OS. 

## Installation

To install lsfgateway, follow the steps below:

Clone the lsfgateway repository or download the binary from the official release page:
bash
Copy code
git clone https://github.com/user/lsfgateway.git
cd lsfgateway
Install dependencies (for Ubuntu):
bash
Copy code
sudo apt-get update
sudo apt-get install -y ffmpeg openssl libwebrtc-dev yq
Build the binary from source (if applicable):
bash
Copy code
cargo build --release
Alternatively, download the pre-built binary and place it in your PATH.
Configuration

The lsfgateway software uses a configuration file in YAML format to define socket parameters, data channels, and other network settings. This configuration file must be specified when starting the software.

Example command to start lsfgateway:

bash
Copy code
./lsfgateway -y configfile.yml
Sample YAML Configuration
A typical configfile.yml will contain information about:

Sockets: Define UDP socket interfaces for ingress and egress.
Data Channels: Configure WebRTC data channels, including encryption and traffic segregation.
Protection: Set up blue and red path protection for reliable stream transport.
Example snippet of a YAML configuration:

yaml
Copy code
sockets:
  - name: ingress_socket
    address: 192.168.1.10
    port: 5000
  - name: egress_socket
    address: 10.1.1.20
    port: 6000

data_channels:
  - name: channel1
    protocol: webrtc
    encryption: true
    protection_switching: blue_red
    fan_out: true
You will later customize these configurations based on your network and streaming needs. More detailed instructions and examples can be found in the full documentation.

Running lsfgateway

Once you have your configfile.yml in place, you can start the software using the following command:

bash
Copy code
./lsfgateway -y /path/to/configfile.yml
This will initialize the UDP streams and set up the WebRTC data channels according to the configuration.

Monitoring and Logs

lsfgateway provides real-time logs to monitor the health of the streams and the data channels. Logs include information about:

Stream status
Data channel state (connected/disconnected)
Network performance (latency, jitter, packet loss)
To view the logs, use:

bash
Copy code
tail -f /var/log/lsfgateway.log
Security Considerations

Encryption: Ensure that all WebRTC channels are encrypted to secure the transport of your streams.
Network Segregation: Utilize trusted/untrusted network segregation by configuring separate network interfaces in the configuration file.
Access Control: Restrict access to the lsfgateway node to trusted sources by configuring firewall rules and access policies.
Troubleshooting

Invalid Configuration: Ensure that the YAML file is correctly formatted. Use yq to validate the structure of your configuration file:
bash
Copy code
yq eval configfile.yml
Connection Issues: If streams are not starting, check that the network interfaces and IP addresses are correctly set in the configuration file.
Logs: Check logs for errors related to WebRTC data channel initialization, encryption, or network issues.
Next Steps

Now that you have the basic understanding of how to configure and run lsfgateway, the next steps include:

Customizing the configuration file for your specific use case (unicast/multicast).
Adding advanced features like fan-out, protection switching, or IP traffic segregation.
For further details, including building configuration files and troubleshooting specific network scenarios, refer to the full documentation and examples.