[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 7

## Topics covered
During this session, the following topics were covered:

Network monitoring and infrastructure management.

OpenNMS Horizon architecture.

Distributed monitoring using OpenNMS Minion.

Automatic network discovery.

ActiveMQ communication.

Monitoring network devices and services.

Centralised infrastructure monitoring.

Ansible Semaphore UI.

Automated execution of Ansible playbooks.

Inventory and credential management.

Docker Compose deployment.

SSH authentication and troubleshooting.

Centralised automation task management.



## Personal Notes and research following this session

OpenNMS Horizon

OpenNMS Horizon is an open-source network monitoring platform designed to monitor network devices, servers, services and distributed infrastructure.

The platform provides network discovery, availability monitoring, performance data collection and event management.

OpenNMS Minion extends monitoring capabilities to remote locations. This is particularly relevant to Sirius Cybernetics Corporation because the organisation plans to establish one new regional office every week.

Instead of deploying an independent monitoring platform in every regional office, Minion components could collect monitoring information from remote networks and communicate with the central OpenNMS Horizon platform.

This approach could improve infrastructure visibility, simplify monitoring administration and support the early identification of network and service failures.

Semaphore UI

Semaphore UI provides a web-based interface for managing and executing Ansible automation tasks.

It enables administrators to manage inventories, repositories, credentials, task templates and automation schedules through a centralised interface.

For Sirius Cybernetics Corporation, Semaphore UI could provide an operational interface for deploying standardised configurations across regional offices.

Configuration files and Ansible playbooks could be maintained within a central Git repository, while Semaphore UI could manage their execution against selected infrastructure components.

Additional personal research

Additional research focused on the following areas:

Distributed network monitoring.

SNMP-based infrastructure monitoring.

Automated network discovery.

Monitoring remote infrastructure through secure VPN connections.

Scheduled execution of Ansible playbooks.

Role-based access control.

Secure storage of automation credentials.

Centralised logging and auditing.

Monitoring system availability and disaster recovery.


## Exercises and results

Exercise 7.1 – OpenNMS Horizon and Minion

The first practical exercise involved deploying an OpenNMS monitoring environment using Docker Compose.

The example environment included OpenNMS Horizon, distributed Minion components and ActiveMQ messaging.

The deployment was based on the minimal-minion-activemq example provided within the module learning materials.

The practical exercise explored the relationship between the central monitoring platform and distributed monitoring locations.

The following commands were used or investigated for managing the containerised environment:

docker compose up -d
docker compose ps
docker ps
docker compose logs

The OpenNMS Horizon service reached a healthy state during the practical investigation.

Network discovery

Network discovery was configured for two example network ranges:

Monitoring location

Network range

N000

172.20.0.0/24

N001

172.20.2.0/24

The exercise explored how OpenNMS could discover and monitor devices located within different network segments.

This demonstrated the potential application of distributed monitoring within the proposed Sirius Cybernetics Corporation infrastructure.

However, further testing would be required to confirm complete device discovery, monitoring accuracy and communication reliability across production VPN connections.

Exercise 7.2 – Semaphore UI and Ansible automation

The second practical exercise involved deploying a Semaphore UI environment using Docker Compose.

The environment included the following components:

Component

Purpose

semaphore

Web-based automation management interface

postgres-semaphore

PostgreSQL database for Semaphore

alma10sd-local

AlmaLinux automation target

ubuntu24sd-local

Ubuntu automation target

The exercise explored the configuration of Ansible inventories, credentials, repositories and task templates.

An Apache installation task was investigated to demonstrate how software deployment could be managed through a centralised automation interface.

The practical investigation encountered several technical issues, including:

Script execution permissions.

Credential and password configuration.

SSH authentication.

Container startup dependencies.

Secret management.

Some permission and configuration issues were resolved, allowing the containerised environment to start.

However, the Apache installation task using password-based authentication encountered authentication problems and was not fully validated.

These limitations provided useful practical experience in troubleshooting automated infrastructure deployments.

Troubleshooting and technical investigation

The practical exercises demonstrated the importance of checking container status, reviewing service logs and validating authentication settings.

Relevant troubleshooting commands included:

docker ps
docker compose ps
docker compose logs
docker logs semaphore

The investigation also highlighted the importance of using SSH keys instead of relying exclusively on password-based authentication.

For a production environment, automation credentials should be protected, access should be restricted and sensitive information should not be stored directly within Git repositories.

Relevance to the case study

OpenNMS and Semaphore UI provide complementary capabilities within the proposed Sirius Cybernetics Corporation infrastructure.

OpenNMS could provide centralised visibility of infrastructure availability, while Semaphore UI could support the execution of automated configuration and deployment tasks.

A standardised monitoring and automation architecture could be replicated across newly established regional offices.

Requirement

Relevance

FR01 – Infrastructure as Code

Automated deployment through reusable configuration files and playbooks.

FR06 – Monitoring

Centralised monitoring using OpenNMS Horizon and distributed Minion components.

FR08 – Package Deployment

Automated software installation using Ansible.

FR11 – Orchestration

Centralised management and execution of automation tasks.

FR12 – Git Integration

Integration of automation repositories with Semaphore UI.

FR13 – SSH Authentication

Secure authentication between automation systems and managed devices.

NFR01 – Scalability

Support for additional regional monitoring locations.

NFR04 – Maintainability

Centralised administration of infrastructure configurations.

NFR05 – Repeatability

Reusable automation task templates.

NFR09 – Auditability

Automation execution records and monitoring events.

Limitations

The practical environment was implemented within a laboratory setting and did not represent a complete production infrastructure.

Further testing would be required to evaluate:

Monitoring performance across multiple regional offices.

OpenNMS communication through VPN connections.

Monitoring platform availability and recovery.

Secure credential management.

SSH key-based authentication.

Automated task execution and recovery following failures.

Backup and restoration of monitoring and automation databases.


## Summary of learning
Through this session, I developed a better understanding of distributed network monitoring and centralised automation management.

I learned how OpenNMS Horizon and Minion components could support the monitoring of geographically distributed infrastructure.

The Semaphore UI exercise demonstrated how Ansible automation tasks could be managed through a centralised web interface.

I also gained practical experience in troubleshooting containerised environments, script permissions, SSH authentication and credential configuration.

The technical difficulties encountered during the exercises highlighted the importance of secure authentication, service dependencies, configuration validation and systematic troubleshooting.

The knowledge gained during this session contributed directly to the proposed architecture for Sirius Cybernetics Corporation.

OpenNMS is recommended for centralised and distributed infrastructure monitoring, while Semaphore UI is proposed as an operational interface for managing Ansible automation tasks.

Further integration and security testing would be required before implementing these technologies in a production environment.
