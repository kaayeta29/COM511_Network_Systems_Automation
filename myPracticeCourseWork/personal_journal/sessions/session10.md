[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 10

## Topics covered

During this session, the following topics were investigated:

Graphical Network Simulator 3 (GNS3).

Network simulation and emulation.

Cisco IOS routers and network devices.

Virtual network topology design.

GNS3 virtual machine deployment using Vagrant and VirtualBox.

Remote Desktop Protocol (RDP).

Cisco router configuration.

IP addressing and network connectivity.

SSH authentication.

Ansible network automation.

Ansible inventories and playbooks.

Automated network device configuration.

Troubleshooting virtual network environments.

Compatibility between modern SSH clients and legacy Cisco IOS devices.


## Personal Notes and research following this session

GNS3 network emulation

GNS3 is a network emulation platform that allows network administrators and engineers to design, configure and test virtual network infrastructures.

Unlike traditional network simulation tools, GNS3 can emulate network devices using compatible operating system images, providing an environment for investigating realistic network configurations.

GNS3 is particularly relevant to Sirius Cybernetics Corporation because the organisation requires a repeatable network architecture that can be deployed across newly established regional offices.

Network configurations could be tested within an isolated GNS3 environment before being applied to production infrastructure.

This approach could reduce configuration errors, minimise operational risks and improve the reliability of automated network deployments.

Ansible network automation

Ansible provides capabilities for automating the configuration of network devices, including Cisco IOS routers.

Ansible inventories define the devices that are managed, while playbooks describe the configuration tasks that should be performed.

The Cisco IOS Ansible collection provides modules that support configuration management, command execution and network information collection.

Relevant modules include:

Ansible module

Purpose

cisco.ios.ios_command

Executes operational commands on Cisco IOS devices.

cisco.ios.ios_config

Applies configuration changes.

cisco.ios.ios_facts

Collects information about network devices.

cisco.ios.ios_interfaces

Manages network interface configurations.

cisco.ios.ios_l3_interfaces

Manages Layer 3 interface configurations.

cisco.ios.ios_vlans

Manages VLAN configurations on supported devices.

cisco.ios.ios_acls

Manages access control lists on supported devices.

For Sirius Cybernetics Corporation, Ansible could be used to automate standardised network configurations across the core data centre and regional offices.

Configuration templates could be maintained within Git, tested in GNS3 and subsequently deployed to compatible production network devices.

Additional research

Additional areas relevant to the proposed architecture include:

Automated network configuration backups.

Configuration validation before production deployment.

Network configuration drift detection.

SSH key-based authentication.

Network segmentation using VLANs.

Automated firewall and access control policies.

Centralised network device inventories.

Configuration rollback procedures.

Network automation testing.

Integration between Git, Ansible and Semaphore UI.

## Exercises and results
GNS3 virtual machine deployment

The practical investigation involved deploying a GNS3 laboratory environment using Vagrant and VirtualBox.

The environment was based on an Ubuntu virtual machine configured to provide remote graphical access and network emulation capabilities.

The following technologies were used:

Technology

Purpose

Vagrant

Automated virtual machine provisioning.

VirtualBox

Virtual machine hosting.

Ubuntu 24.04 LTS

Laboratory operating system.

RDP

Remote graphical access.

GNS3

Network emulation and topology design.

Ansible

Automated network configuration.

SSH

Remote network device administration.

Relevant virtual machine management commands included:

vagrant up
vagrant status
vagrant ssh

The GNS3 virtual machine was accessed through Remote Desktop Protocol using the laboratory address:

192.168.56.10

Several technical difficulties were encountered during the initial deployment, including graphical interface problems and host port conflicts.

Troubleshooting and reconfiguration enabled remote access to the Ubuntu laboratory environment.

GNS3 graphical environment troubleshooting

During the practical investigation, problems occurred when launching graphical applications and accessing terminal windows within the remote desktop environment.

The investigation included checking the graphical display environment and identifying whether GNS3 windows were running.

Relevant diagnostic commands included:

echo $DISPLAY

ps aux | grep gns3

xwininfo -root -tree | grep -i gns3

tail -n 30 /tmp/openbox.log

The troubleshooting process helped identify graphical environment and window management issues.

This experience demonstrated the importance of systematic troubleshooting when working with virtualised infrastructure.

Cisco IOS network devices

The practical materials included Cisco IOS images for network emulation, including Cisco 3725 and Cisco 7200 platforms.

These devices provided a laboratory environment for investigating router configuration, network connectivity and automation.

GNS3 allows administrators to connect virtual routers, switches and end devices to investigate network behaviour before implementing equivalent configurations in production.

SSH connectivity and compatibility

During the practical investigation, an SSH connection was established to a laboratory Cisco IOS router using the following IP address:

192.168.122.3

The initial SSH connection encountered compatibility issues because the laboratory router supported legacy cryptographic algorithms that were disabled by default in the modern SSH client.

A temporary laboratory connection was established using explicitly enabled compatibility options:

ssh \
  -o KexAlgorithms=+diffie-hellman-group1-sha1 \
  -o HostKeyAlgorithms=+ssh-rsa \
  -o Ciphers=+aes128-cbc \
  -o MACs=+hmac-sha1 \
  username@192.168.122.3

The username in this example should be replaced with the appropriate laboratory account.

The successful SSH connection demonstrated that remote access to the emulated network device was possible.

However, the legacy cryptographic algorithms used during this investigation are unsuitable for the proposed production infrastructure.

Production devices should support modern cryptographic algorithms, secure SSH authentication and regularly maintained operating system versions.

Ansible inventory and router automation

The practical investigation also explored the preparation of an Ansible inventory for managing Cisco network devices.

The laboratory inventory was located at:

/root/cisco/hosts

Ansible inventories allow administrators to organise network devices into groups and define connection parameters.

An illustrative inventory for a Cisco IOS router is shown below:

[cisco_routers]
router1 ansible_host=192.168.122.3

[cisco_routers:vars]
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios

Authentication credentials should be managed securely rather than stored directly in plaintext configuration files.

An illustrative Ansible playbook for collecting router information is shown below:

---
- name: Verify Cisco router configuration
  hosts: cisco_routers
  gather_facts: false

  tasks:
    - name: Display interface information
      cisco.ios.ios_command:
        commands:
          - show ip interface brief
      register: router_output

    - name: Display command results
      ansible.builtin.debug:
        var: router_output.stdout_lines

The playbook could be executed using:

ansible-playbook -i hosts verify-router.yml

This example demonstrates how Ansible could collect network device information without manually accessing each router.

The successful SSH connection provided a foundation for further network automation. However, complete execution of the router configuration playbook and automated switch configuration have not yet been confirmed by the available practical evidence.

Relevance to the case study

GNS3 and Ansible could provide a controlled environment for testing and validating the proposed Sirius Cybernetics Corporation network architecture.

A standard regional office network configuration could be developed, tested and maintained within a central Git repository.

Following successful validation, Ansible could apply the approved configurations to compatible network devices.

Requirement

Relevance

FR01 – Infrastructure as Code

Network configurations defined through reusable automation files.

FR04 – Firewall

Testing and automated configuration of supported traffic filtering policies.

FR05 – VPN

Testing network connectivity and routing associated with regional VPN connections.

FR11 – Orchestration

Automated execution of network configuration tasks.

FR12 – Git Integration

Version-controlled network configurations.

FR13 – SSH Authentication

Secure remote administration of network devices.

NFR01 – Scalability

Repeatable configuration of additional regional offices.

NFR04 – Maintainability

Centralised network configuration management.

NFR05 – Repeatability

Reusable network configuration templates.

NFR06 – Idempotency

Consistent configuration management using appropriate Ansible modules.

NFR09 – Auditability

Configuration history and automation execution records.

Proposed production workflow

The proposed network automation workflow for Sirius Cybernetics Corporation consists of the following stages:

Develop standardised network configurations.

Store configuration files and Ansible playbooks in Git.

Create a representative network topology in GNS3.

Test addressing, routing and connectivity.

Validate firewall rules and network segmentation.

Test Ansible automation tasks.

Review and approve configuration changes.

Deploy approved configurations to production network devices.

Monitor network availability using OpenNMS.

Maintain configuration backups and rollback procedures.

Limitations

The laboratory investigation identified several limitations:

Compatibility issues between modern SSH clients and legacy Cisco IOS images.

Virtualisation and host architecture compatibility.

Graphical interface and remote desktop problems.

Host port conflicts.

Limited verification of complete automated router and switch configurations.

Differences between emulated devices and modern production hardware.

Potential licensing restrictions associated with proprietary network operating system images.

Further testing would be required to confirm the reliability, security and scalability of automated network configuration across multiple regional offices.



## Summary of learning
Through this session, I developed a better understanding of network emulation and automated network configuration.

I gained practical experience working with GNS3, Vagrant, VirtualBox, Ubuntu and remote desktop environments.

The SSH investigation helped me understand the importance of authentication, cryptographic compatibility and secure remote administration.

I also explored how Ansible inventories and playbooks could support centralised management of Cisco network devices.

The technical difficulties encountered during the practical investigation improved my understanding of troubleshooting virtual infrastructure, graphical environments and network connectivity.

This session contributed directly to the proposed Sirius Cybernetics Corporation architecture by demonstrating the potential value of testing network configurations before production deployment.

GNS3 is therefore recommended as a laboratory testing and validation platform, while Ansible is recommended as the primary network configuration automation tool.

Further practical validation would be required before implementing automated network configuration across the complete production infrastructure.
