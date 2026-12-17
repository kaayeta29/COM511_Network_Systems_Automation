[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 9

## Topics covered
During this session, the following topics were covered:

Virtual Private Networks (VPNs).

Network virtualisation and tunnelling protocols.

Site-to-site VPN connections.

Remote access VPNs (Road Warrior).

Peer-to-peer VPN connections.

Network encryption and secure communication.

SSH tunnelling.

OPNsense firewall and routing platform.

Comparison between OPNsense and pfSense.

WireGuard, OpenVPN and IPsec.

Firewall configuration and network security.

DHCP and DNS integration.

User authentication and access management.

Automated OPNsense configuration using Ansible.

Deployment of OPNsense using Vagrant and a BSD-based virtual machine.



## Personal Notes and research following this session

Virtual Private Networks

A Virtual Private Network (VPN) enables secure communication between devices or networks across a public network such as the Internet.

VPN technologies use tunnelling and encryption to protect network traffic against unauthorised access and interception.

Two important VPN deployment models were investigated during this session.

VPN type

Description

Application to the case study

Site-to-site VPN

Connects separate private networks through an encrypted tunnel.

Connecting regional offices to the central data centre.

Remote access VPN

Allows individual users to access private network resources remotely.

Providing secure remote access for authorised employees and administrators.

Site-to-site VPN technology is particularly relevant to Sirius Cybernetics Corporation because the organisation requires secure communication between its central data centre and newly established regional offices.

OPNsense

OPNsense is an open-source firewall and routing platform based on FreeBSD.

It integrates several networking and security technologies within a centralised management interface.

Its capabilities include:

Firewall rules and traffic filtering.

Network Address Translation (NAT).

DHCP services.

DNS services.

WireGuard VPN.

OpenVPN.

IPsec VPN.

User authentication.

Network routing.

Captive portal functionality.

Network traffic monitoring.

OPNsense provides an alternative to configuring individual Linux networking and security components manually.

For Sirius Cybernetics Corporation, OPNsense could potentially be deployed as a standardised network security gateway within regional offices.

Comparison of VPN technologies

Technology

Advantages

Limitations

WireGuard

Lightweight design, modern cryptography and relatively simple configuration.

Requires additional mechanisms for centralised user management and configuration distribution.

OpenVPN

Mature technology with flexible authentication and configuration options.

More complex configuration and potentially greater processing overhead.

IPsec

Established enterprise VPN technology with broad interoperability.

Configuration and troubleshooting can be complex.

SSH tunnelling

Useful for secure administrative connections and individual service forwarding.

Limited suitability for connecting complete regional networks.

WireGuard remains the recommended VPN technology for the proposed Sirius Cybernetics Corporation architecture because of its relatively simple configuration and suitability for automated deployment.

OPNsense represents an alternative integrated platform that could be investigated further if the organisation requires a comprehensive firewall and VPN management interface.

OPNsense automation using Ansible

Additional research identified an Ansible collection for remotely managing OPNsense configurations.

This collection could potentially support the automation of:

Firewall rules.

Network interfaces.

VPN configurations.

Network aliases.

Routing policies.

Selected network services.

Integration with Ansible and Git could allow standardised configurations to be maintained centrally and applied to regional offices.

This approach supports the Infrastructure as Code principles discussed throughout the module.


## Exercises and results
Exercise 9.1 – OPNsense virtual environment

The practical exercise focused on investigating OPNsense within a virtualised laboratory environment using Vagrant.

The provided vagrant-opnsense project was designed to deploy an OPNsense environment using a BSD-based virtual machine.

Unlike the Ubuntu and AlmaLinux environments investigated during previous sessions, OPNsense is based on FreeBSD and therefore requires a compatible virtual machine environment.

The exercise materials are available at:

https://github.com/kaayeta29/COM511_Network_Systems_Automation/tree/main/sessions/session9/vagrant-opnsense

The documented deployment procedure includes the following commands:

cd sessions/session9/vagrant-opnsense

vagrant up

vagrant status

Following successful deployment, the OPNsense web-based management interface is expected to be available at:

https://192.168.56.56/

The laboratory environment provides an opportunity to investigate firewall rules, network interfaces, VPN configuration and network services.

The successful deployment of the OPNsense virtual machine and establishment of operational VPN tunnels have not yet been independently verified in the available practical evidence.

Road Warrior VPN configuration

A Road Warrior VPN allows an individual remote user to establish a secure connection to an organisation's private network.

The proposed configuration process includes:

Selecting an appropriate VPN protocol.

Configuring the VPN gateway.

Generating authentication credentials or cryptographic keys.

Configuring the VPN client.

Defining permitted internal network resources.

Configuring appropriate firewall rules.

Establishing the encrypted connection.

Testing connectivity and access permissions.

For Sirius Cybernetics Corporation, this configuration could provide authorised administrators with secure remote access to infrastructure management services.

Peer-to-peer and site-to-site VPN configuration

A site-to-site VPN establishes an encrypted connection between two private networks.

The proposed architecture uses a central VPN gateway within the core data centre and regional VPN gateways within individual offices.

The configuration process would include:

Defining the central and regional network address ranges.

Configuring VPN gateways at both locations.

Generating and securely exchanging authentication keys.

Configuring VPN peers and permitted network routes.

Defining firewall rules.

Establishing the encrypted tunnel.

Testing connectivity between authorised network segments.

Monitoring VPN availability.

A hub-and-spoke architecture is recommended for Sirius Cybernetics Corporation, with the central data centre operating as the primary VPN hub.

This would simplify centralised management as additional regional offices are established.

Relevance to the case study

Requirement

Relevance

FR01 – Infrastructure as Code

Automated management of network security configurations.

FR02 – DHCP

Integrated DHCP services within OPNsense.

FR03 – DNS

Integrated DNS services and forwarding.

FR04 – Firewall

Centralised configuration of network traffic filtering rules.

FR05 – VPN

Secure communication between regional offices and the data centre.

FR11 – Orchestration

Automated execution of network configuration tasks.

FR12 – Git Integration

Version-controlled firewall and VPN configurations.

FR13 – SSH Authentication

Secure administrative access to compatible infrastructure components.

NFR01 – Scalability

Repeatable deployment of regional VPN gateways.

NFR04 – Maintainability

Standardised network security configurations.

NFR05 – Repeatability

Reusable VPN and firewall configuration templates.

NFR09 – Auditability

Configuration change tracking and security logging.

Security considerations

The proposed VPN infrastructure should incorporate the following security controls:

Unique cryptographic keys for individual VPN peers.

Secure storage of authentication credentials.

Network segmentation.

Least-privilege firewall policies.

Restricted administrative access.

Regular software and security updates.

Monitoring of VPN availability.

Centralised security logging.

Configuration backups.

Removal or revocation of compromised credentials.

A VPN connection should not automatically grant unrestricted access to all internal network resources.

The proposed architecture should therefore combine encrypted communication with network segmentation, authentication and Zero Trust security principles.

Limitations

The OPNsense laboratory environment does not represent the complete production infrastructure required by Sirius Cybernetics Corporation.

Further testing would be required to evaluate:

VPN throughput and network latency.

Scalability across multiple regional offices.

VPN reconnection following network failures.

Firewall policy effectiveness.

Automated configuration through Ansible.

Compatibility with the proposed WireGuard architecture.

Gateway redundancy and disaster recovery.

Secure remote access and authentication.



## Summary of learning
Through this session, I developed a better understanding of VPN technologies and their role in securing communication between geographically distributed networks.

I learned the differences between site-to-site VPNs, remote access VPNs and SSH tunnelling.

The investigation of OPNsense demonstrated how firewall, routing, DHCP, DNS, authentication and VPN technologies can be integrated within a single network security platform.

I also explored how Ansible could support the automated configuration of network security appliances.

The session highlighted the importance of encryption, secure key management, network segmentation and restricted administrative access.

The knowledge gained during this session contributed directly to the proposed Sirius Cybernetics Corporation architecture, particularly the design of secure communication between regional offices and the central data centre.

WireGuard and nftables remain the recommended components of the proposed Linux-based network security architecture, while OPNsense represents a potential integrated alternative for future investigation.

Further practical validation would be required before deploying the proposed VPN infrastructure in a production environment.
