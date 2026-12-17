[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 6

## Topics covered

During this session, the following topics were covered:

Docker Compose and multi-container applications.

Declarative configuration using YAML files.

Container networking and communication.

Port mapping between containers and the host operating system.

Deployment of multiple Apache web servers.

Deployment of WordPress and MariaDB.

Persistent storage using Docker volumes.

Container lifecycle management.

Application configuration using environment variables.

WordPress command-line interface (WP-CLI).

## Personal Notes and research following this session
Docker Compose is a tool that simplifies the deployment and management of applications consisting of multiple containers. Instead of manually creating and configuring individual containers, Docker Compose allows administrators to define application services, networks and volumes within a single YAML configuration file.

This technology is relevant to the proposed infrastructure for Sirius Cybernetics Corporation, as the company requires a repeatable and automated approach to deploying applications across newly established regional offices.

Docker Compose could allow administrators to maintain standardised application configurations within a central Git repository and deploy them automatically using Ansible.

Compared with Kubernetes, Docker Compose provides a simpler approach to managing applications on individual servers. Therefore, Docker Compose is proposed for smaller regional workloads, while Kubernetes is recommended for more complex workloads within the core data centre.

Additional research identified the importance of persistent storage, container health checks, restart policies, secure credential management and network isolation.



## Exercises and results

Exercise 6.1 – Multiple Apache containers

The first practical exercise involved deploying two Apache web server containers using Docker Compose.

The configuration defined two independent web server services:

Service

Host port

Container port

apache-1

8081

80

apache-2

8082

80

Separate host ports allowed both Apache containers to operate simultaneously without conflicting with each other.

The following commands are relevant to managing and verifying the deployment:

docker compose up -d
docker compose ps
docker ps
docker compose logs

The web services can be accessed using:

http://localhost:8081
http://localhost:8082

This exercise demonstrated how multiple application instances could be defined and managed through a single configuration file.

Exercise 6.2 – WordPress and MariaDB

The second practical exercise explored the deployment of a multi-container application consisting of WordPress and MariaDB.

WordPress provides the application interface, while MariaDB provides the database service required to store application data.

Docker Compose enables both services to be defined within the same application configuration and connected through a container network.

The exercise also explored the use of WP-CLI for command-line administration of WordPress.

This architecture demonstrates how application components with different responsibilities can be deployed and managed together.

Relevance to the case study

For Sirius Cybernetics Corporation, Docker Compose could support the automated deployment of applications and services across regional offices.

Reusable Compose files could be stored in Git and deployed through Ansible, reducing manual configuration and improving consistency.

This practical investigation relates to the following requirements:

Requirement

Relevance

FR01 – Infrastructure as Code

Declarative application configuration using YAML files.

FR10 – Containerisation

Deployment of containerised applications.

FR11 – Orchestration

Management of multiple application containers.

FR12 – Git Integration

Version-controlled application configuration.

NFR01 – Scalability

Repeatable deployment across regional offices.

NFR04 – Maintainability

Centralised management of application configurations.

NFR05 – Repeatability

Consistent application deployment using reusable files.

Limitations

Docker Compose is primarily designed for managing containerised applications on individual Docker hosts. It does not provide the same multi-node orchestration, automated scheduling and cluster-level recovery capabilities as Kubernetes.

Production deployment would also require secure management of database credentials, persistent storage, backup procedures, trusted container images and appropriate network security controls.

Further testing would be required to evaluate application recovery following container or host failures.


## Summary of learning
Through this session, I developed a better understanding of containerisation and the management of multi-container applications using Docker Compose.

I learned how YAML configuration files can define multiple services, port mappings, networks and application dependencies.

The practical exercises helped me understand how independent containers can communicate and provide a complete application environment.

I also identified the importance of persistent storage, secure credential management and container networking.

The knowledge gained during this session contributed directly to the proposed automation architecture for Sirius Cybernetics Corporation.

Docker Compose is considered a suitable solution for smaller regional application deployments, while Kubernetes provides a more appropriate solution for complex distributed workloads within the core data centre.
