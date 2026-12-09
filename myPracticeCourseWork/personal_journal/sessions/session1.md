[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 1

## Topics covered
*What topics were covered in this session*
During this session, the following topics were introduced:

Network Systems Automation.

DevOps and DevSecOps.

Infrastructure as Code (IaC).

Git and GitHub version control.

Configuration Management Databases (CMDB).

Operating system architecture.

Virtualisation and virtual machines.

Type 1 and Type 2 hypervisors.

VirtualBox and Vagrant.

Network Address Translation (NAT).

Network port forwarding.

Linux package management.

Manual and automated Apache web server provisioning.

## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
Infrastructure as Code

Infrastructure as Code allows infrastructure configurations to be defined and managed through code rather than manually configuring individual systems.

This approach improves consistency, repeatability and scalability while reducing human errors. Git can be used as a central source of truth for infrastructure configurations, allowing administrators to track changes and maintain previous configuration versions.

For Sirius Cybernetics Corporation, this approach would support the deployment of new regional offices every week using standardised infrastructure configurations.

Virtualisation

Virtualisation allows multiple virtual machines to operate on a single physical server while maintaining separate operating environments.

Feature

Type 1 Hypervisor

Type 2 Hypervisor

Installation

Directly on physical hardware

On a host operating system

Examples

VMware ESXi, Hyper-V

VirtualBox, VMware Workstation

Typical use

Enterprise data centres

Development and testing

Resource overhead

Generally lower

Generally higher

VirtualBox is suitable for laboratory experiments, whereas a bare-metal virtualisation platform such as Proxmox VE could be considered for the production infrastructure of Sirius Cybernetics Corporation.

Vagrant and Automated Provisioning

Vagrant simplifies the creation and configuration of virtual machines through a configuration file called a Vagrantfile.

Instead of manually configuring every virtual machine, administrators can define operating systems, network settings, resource allocations and provisioning scripts in reusable configuration files.

This approach could help Sirius Cybernetics Corporation develop consistent testing environments before deploying configurations to regional offices.
Additional Research

Further research areas identified following this session include:

Comparing manual infrastructure configuration with Infrastructure as Code.

Comparing VirtualBox with Proxmox VE for enterprise virtualisation.

Investigating the advantages of reusable infrastructure templates.

Understanding how version control supports infrastructure auditing and configuration recovery.

Relevant technical resources:

Git Documentation

Vagrant Documentation

VirtualBox Documentation

Proxmox VE Documentation

Session 1 Teaching Examples

## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*
Exercise 1.1 – Git for Infrastructure as Code

Objective

To create a personal GitHub repository and investigate how Git can support infrastructure configuration management and technical documentation.

Implementation

A personal fork of the COM511 Network Systems Automation repository was created. The repository provides access to teaching materials, practical examples and a personal journal for recording learning outcomes.

My repository:

COM511 Network Systems Automation

Result

The personal repository is available, and the personal journal has been updated with my previous computing experience and learning reflections.

Evidence

The repository structure and commit history provide evidence of version-controlled documentation.

Exercise 1.2 – VirtualBox

Objective

To investigate virtualisation by creating a virtual machine using VirtualBox.

Methodology

The exercise involves:

Installing Oracle VirtualBox.

Obtaining a Linux ISO image.

Creating a virtual machine.

Allocating CPU, memory and storage resources.

Installing and starting the guest operating system.

Result and evidence

The original Session 1 virtual machine and installation evidence require verification.

Vagrant Networking and Manual Apache Installation

Objective

To investigate virtual machine provisioning, NAT networking, port forwarding and Linux package management.

The following Vagrant configuration enables HTTP port forwarding:

config.vm.network "forwarded_port", guest: 80, host: 8080

The following commands can be used to install Apache manually on Ubuntu:

sudo apt-get update
sudo apt-get install -y apache2
sudo systemctl status apache2

The web server can be tested using:

curl http://localhost

The forwarded web service can be accessed from the host computer using:

http://localhost:8080

Result and evidence

The original practical results require verification.

Exercise 1.4 – Automated Apache Provisioning

Objective

To investigate how Vagrant can automate the installation of software packages and services.

The following shell provisioner automatically installs Apache on an Ubuntu virtual machine:

config.vm.provision "shell", inline: <<-SHELL
  apt-get update
  apt-get install -y apache2
SHELL

The virtual machine can be provisioned using:

vagrant up

Expected result

Apache should be installed automatically during virtual machine provisioning without requiring manual package installation.

Result and evidence

The original implementation evidence requires verification.

Relevance to the case study

Automated provisioning could reduce the time required to configure servers for newly established regional offices.

Exercise 1.5 – Apache Provisioning on Rocky Linux

Objective

To investigate differences between Ubuntu and Rocky Linux package management and service configuration.

Rocky Linux uses the httpd package instead of apache2.

Example commands:

sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo systemctl enable --now firewalld
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

An example web page can be created using:

echo "Sirius Cybernetics Corporation" | sudo tee /var/www/html/index.html

The service can be tested using:

sudo systemctl status httpd
curl http://localhost

Security consideration

Allowing HTTP traffic through the firewall is preferable to disabling the firewall completely.

Result and evidence

This challenging exercise requires further practical verification before a successful implementation can be reported.


## Summary of learning
*What did you learn through these exercises*
This session introduced the fundamental concepts of network systems automation and Infrastructure as Code.

I developed an understanding of how Git supports version control, how virtualisation provides isolated computing environments and how Vagrant can simplify infrastructure provisioning.

The session also introduced the differences between manual and automated software installation, demonstrating how reusable configuration files can reduce repetitive administrative tasks.

These concepts are relevant to Sirius Cybernetics Corporation because the organisation requires a scalable and repeatable approach to deploying infrastructure across its expanding network of regional offices.

The knowledge introduced during this session provides a foundation for more advanced automation technologies, including Ansible, Docker and Kubernetes.
