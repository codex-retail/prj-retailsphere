
Project: E-Commerce Microservices Application — Astronomy Shop

Role: Cloud & DevOps Engineer
Experience Level: 4 Years
Interview Type: Project-Based, Technical and Scenario-Based
Difficulty: Intermediate to Advanced

1. Project Overview

Project Information | Details
Application | OpenTelemetry Astronomy Shop
Architecture | Microservices
Project Type | E-Commerce DevSecOps
Role | Cloud & DevOps Engineer
Source Control | Git and GitHub
Project Management | Jira
Documentation | Confluence
Team Communication | Microsoft Teams
Development Environment | GitHub Codespaces
Containerization | Docker and Docker Compose
Cloud Platform | AWS (planned implementation)
CI/CD | Planned implementation
Monitoring | OpenTelemetry-based observability

This is a hands-on DevOps training project based on an open-source application. Describe completed activities as practical experience, simulated incidents as exercises, and upcoming implementations as planned work. Do not claim production deployments or incidents that have not been personally performed and verified.

2. Project Introduction and Responsibilities

Q1. Tell me about your recent project and your responsibilities.

Answer:

I am working on an E-Commerce DevSecOps project based on the open-source OpenTelemetry Astronomy Shop application.

It is a microservices-based application that allows customers to browse products, manage shopping carts and complete simulated purchases.

The application contains multiple independent services, including frontend, product catalog, cart, checkout, payment, shipping, recommendation, currency and notification services.

From the DevOps perspective, my responsibilities include managing repositories, maintaining branching strategies, preparing deployment environments, managing containerized applications, troubleshooting deployment issues and maintaining technical documentation.

We use GitHub for source code management, Jira for task tracking, Confluence for technical documentation and Microsoft Teams for team communication.

Our objective is to make application deployments consistent, repeatable, secure and easier to maintain.

Q2. What are your day-to-day activities as a DevOps Engineer?

Answer:

My day usually starts with a stand-up meeting where we discuss previous progress, current priorities and blockers.

After that, I review my assigned Jira tickets and prioritize activities based on business requirements.

My regular activities include:

- Reviewing repository changes.
- Creating and managing feature branches.
- Reviewing pull requests.
- Preparing deployment configurations.
- Deploying containerized applications.
- Checking application health.
- Troubleshooting infrastructure and application issues.
- Coordinating with developers and infrastructure teams.
- Maintaining Confluence documentation.

Whenever there is a deployment issue, I collect relevant evidence, investigate the root cause and coordinate with the responsible team.

Q3. How do different teams collaborate?

Answer:

Developers maintain application code, QA engineers validate functionality, DevOps engineers manage infrastructure and delivery, and security engineers review security controls.

We coordinate through Jira tickets, Microsoft Teams, technical documentation and GitHub pull requests.

Application quality and security are shared responsibilities.

Q4. What is the difference between Jira and Confluence?

Answer:

Jira is used to track tasks, responsibilities, deadlines and progress.

Confluence is used to maintain technical documentation, architecture diagrams, deployment procedures and troubleshooting guides.

For example, our deployment activity is tracked in Jira, while its implementation procedure is documented in Confluence.

Q5. Explain the complete workflow from receiving a Jira ticket to deployment.

Answer:

Whenever I receive a Jira ticket, I review the requirement, implementation scope and acceptance criteria.

If anything is unclear, I discuss it with the technical lead or concerned developer.

Once the requirement is clear, I create a feature branch linked to the Jira task.

After implementation, I validate the changes locally, commit them and raise a pull request.

Once the changes are reviewed and approved, they are merged into the appropriate integration branch.

After deployment, I perform smoke testing, verify application health and update the documentation in Confluence.

I close the ticket only after the acceptance criteria are satisfied.

mermaid

flowchart TD
    A[Jira Requirement] --> B[Feature Branch]
    B --> C[Implementation and Validation]
    C --> D[Commit and Push]
    D --> E[Pull Request and Review]
    E --> F[Merge Approved Changes]
    F --> G[Deployment]
    G --> H[Smoke Testing]
    H --> I[Confluence Documentation]
    I --> J[Jira Closure]


Q6. What are acceptance criteria?

Answer:

Acceptance criteria are measurable conditions that must be satisfied before a task can be considered complete.

For our application deployment task, acceptance criteria may include:

- Successful application startup.
- Application accessibility.
- Business functionality verification.
- Technical documentation.
- Required testing evidence.

3. Git and GitHub

Q7. What is the difference between Git and GitHub?

Answer:

Git is a distributed version control tool used to track source code changes.

GitHub is a platform used to host Git repositories, collaborate with team members and review code through pull requests.

In our project, we use Git commands locally and GitHub for team collaboration.

Q8. Why did you create a GitHub organization?

Answer:

We created the cloudops-engineering organization to manage project repositories centrally.

This allows us to manage repository ownership, user access, team permissions, collaboration and security policies.

Repositories should belong to the organization rather than depending entirely on individual developers.

Q9. How did you import an existing application into your organization's GitHub repository?

Answer:

The application source code was available in an existing open-source repository.

We cloned the upstream repository and imported the application source into our organizational repository through a development branch.

One important issue during source migration is that hidden configuration files can be missed when copying files using wildcard commands.

For example, mv * does not normally include files such as .env, .gitignore and .github.

For a controlled migration, I verify the required configuration files, licensing, repository structure, branches and tags.

Where Git history preservation is required, I use an appropriate repository migration process rather than copying only the source files.

Q10. What is the difference between cloning and forking?

Answer:

Cloning creates a local copy of a Git repository.

Forking creates a separate hosted repository under another account or organization, maintaining an upstream relationship.

We used cloning for our initial source import.

Q11. What is a Personal Access Token?

Answer:

A Personal Access Token is a credential used for authorized GitHub operations.

I prefer organization-approved authentication methods such as Git Credential Manager, GitHub CLI or SSH.

If a PAT is required, I use minimum permissions, configure an expiration date and store it securely.

For automation, I prefer GitHub Apps, scoped workflow credentials or short-lived workload identities where appropriate.

Tokens must never be committed to source code or exposed in documentation.

Q12. Why do you configure Git username and email?

Answer:

Git uses this information to identify the author of a commit.

These settings identify commit authorship but do not authenticate us to GitHub.

bash

git config user.name "Your Name"
git config user.email "your-approved-email@example.com"


Q13. What is the .git directory?

Answer:

The .git directory contains Git repository metadata, including commit history, branch references and configuration.

We should not overwrite the .git directory when importing source files into another initialized repository.

Q14. Explain git add, git commit and git push.

Answer:

- git add stages intended changes.
- git commit records staged changes locally.
- git push sends commits to the remote repository.

bash

git status
git diff
git add path/to/changed-file
git diff --cached
git commit -m "ECD-12: Document application architecture"
git push -u origin HEAD


Before committing, I review my changes and ensure sensitive files are excluded.

Q15. What is the difference between git fetch and git pull?

Answer:

git fetch downloads remote changes without integrating them into my current branch.

git pull downloads and integrates changes into my current branch according to the configured Git strategy.

I use fetch when I want to review incoming changes before integrating them.

4. Git Branching Strategy and Pull Requests

Q16. What Git branching strategy do you follow?

Answer:

Our project uses main and develop branches.

The main branch represents stable, approved application code, while develop is used for integrating development changes.

For individual requirements, engineers create feature or bug-fix branches from the appropriate base branch.

Once implementation is completed, they raise a pull request for review before merging.

Branch | Purpose
main | Stable, release-ready code
develop | Integration of ongoing development
feature/* | New features and engineering changes
bugfix/* | Bug fixes
hotfix/* | Urgent fixes to released code

mermaid

flowchart TD
    A[develop] --> B[feature/A]
    A --> C[feature/B]
    B --> D[Pull Request]
    C --> D
    D --> E[Review and Automated Checks]
    E --> F[develop Integration]
    F --> G[Release Approval]
    G --> H[main]


Q17. Why should developers avoid direct pushes to main?

Answer:

Direct pushes can introduce unreviewed changes into stable code.

We follow a pull request process so changes can be reviewed, tested and approved before merging.

For production repositories, I recommend enforceable branch protection rules and mandatory automated checks.

Q18. What is a pull request?

Answer:

A pull request is a proposal to review and merge changes from one branch into another.

In our project, we pushed the imported application code to develop, created a pull request and merged it into main.

Q19. Who should review and approve a pull request?

Answer:

An authorized reviewer, technical lead or code owner should review the changes.

The reviewer checks whether requirements are satisfied, code and configuration quality, security concerns, testing results and potential impact.

Q20. What is branch protection?

Answer:

Branch protection or rulesets are used to prevent uncontrolled changes to important branches.

They can enforce:

- Pull request reviews.
- Required approvals.
- Successful pipeline checks.
- Restrictions on direct pushes.
- Restrictions on force pushes.

Our training repository encountered a GitHub plan limitation affecting enforcement. Therefore, we follow the review process manually for now.

Manual review is not equivalent to enforced production branch protection.

Q21. You and another developer modified the same file. How would you resolve a merge conflict?

Answer:

I first fetch the latest repository changes and integrate the target branch into my feature branch.

bash

git fetch origin
git switch feature/deployment
git merge origin/develop
git status


If Git reports conflicts, I identify the affected files.

I review both sets of changes and understand their purpose before resolving the conflict.

If the changes involve business logic that I do not own, I coordinate with the concerned developer.

Once resolved, I validate the application, stage the affected files, commit the changes and update the pull request.

bash

git add path/to/resolved-file
git commit -m "Resolve deployment configuration conflict"
git push


My priority is to preserve the intended functionality of both changes.

Q22. A developer pushed incorrect changes to a shared branch. How would you undo them?

Answer:

If the incorrect commit has already been pushed to a shared branch, I generally prefer git revert.

bash

git revert COMMIT_ID


It creates a new commit that reverses the selected changes without rewriting the existing Git history.

I avoid force-pushing a reset of a shared branch because other engineers may already be working with its commits.

Q23. What is the difference between git reset, git restore and git revert?

Answer:

Command | Purpose
git restore | Restore file contents or unstage changes
git reset | Adjust the staging area or local commit history
git revert | Create a new commit that reverses an earlier commit

For shared branches, git revert is generally safer.

Q24. How do you associate Jira tickets with Git changes?

Answer:

We include the Jira issue key in branch names, commit messages and pull request descriptions.

Example:

bash

git switch -c feature/ECD-12-architecture-review origin/develop


Commit message:

text

ECD-12: Document application architecture


This improves traceability.

Automatic development links in Jira require a correctly configured GitHub–Jira integration.

5. Application Architecture

Q25. Explain your application architecture and how a request flows through it.

Answer:

Our application follows a microservices architecture where different business functionalities are handled by independent services.

The Envoy frontend proxy acts as the browser-facing entry point.

It forwards incoming requests to the frontend application. Based on the user's action, the frontend communicates with the required backend services.

For example, when a customer adds a product to the cart and proceeds to checkout, multiple services are involved, including product catalog, cart, checkout, payment and shipping.

mermaid

flowchart TD
    U[Customer] --> P[Envoy Frontend Proxy]
    P --> F[Frontend Application]
    subgraph B[Backend Microservices]
        PC[Product Catalog]
        CA[Cart]
        CH[Checkout]
        PY[Payment]
        SH[Shipping]
        CU[Currency]
        RE[Recommendation]
        EM[Email]
        AD[Ads]
    end
    F --> PC
    F --> CA
    F --> CH
    F --> CU
    F --> RE
    F --> AD
    F --> SH
    CH --> CA
    CH --> PC
    CH --> PY
    CH --> SH
    CH --> CU
    CH --> EM
    PC --> PG[(PostgreSQL)]
    CA --> V[(Valkey)]


This is a simplified illustration of the shopping flow, not an exhaustive dependency diagram.

Q26. Is your application monolithic or microservices-based?

Answer:

It is a microservices-based application.

Different functionalities are divided into separate services that can be independently developed and deployed.

Q27. What is the difference between monolithic and microservices architecture?

Answer:

In a monolithic application, most functionalities are packaged and deployed together.

In microservices architecture, functionalities are divided into independently deployable components.

Microservices provide flexibility for individual service deployments and scaling, but introduce additional networking, data consistency and operational complexity.

Q28. Which programming languages are used in your application?

Answer:

The upstream Astronomy Shop application uses multiple programming languages.

Examples include:

Service | Technology
Frontend | Next.js and TypeScript
Product Catalog | Go
Cart | .NET
Checkout | Go
Payment | JavaScript
Shipping | Rust
Recommendation | Java
Email | Ruby

As a DevOps Engineer, I need to understand service build processes, dependencies, configuration and deployment requirements.

Q29. What is the purpose of Envoy Proxy?

Answer:

Envoy acts as a reverse proxy that receives incoming requests and routes them to configured upstream services.

It provides a controlled entry point and avoids exposing every backend service directly.

Only required interfaces should be exposed.

Q30. What happens when a customer adds a product to the cart?

Answer:

The request travels through the frontend proxy to the frontend application.

The frontend communicates with the cart service using gRPC.

The cart service accesses Valkey to maintain shopping cart information.

mermaid

flowchart LR
    A[Customer] --> B[Envoy Proxy]
    B --> C[Frontend]
    C -->|gRPC| D[Cart Service]
    D --> E[(Valkey)]


Q31. Explain the checkout flow.

Answer:

The checkout service coordinates multiple business services.

It retrieves cart information, product details and currency information, processes simulated payment, arranges shipping and requests email confirmation.

mermaid

flowchart TD
    A[Frontend] --> B[Checkout]
    B --> C[Cart]
    B --> D[Product Catalog]
    B --> E[Currency]
    B --> F[Payment]
    B --> G[Shipping]
    B --> H[Email]


Depending on the deployment configuration, checkout can also produce events for downstream Kafka-based processing.

Q32. Why are PostgreSQL and Valkey used?

Answer:

PostgreSQL provides relational data storage, including product catalog information.

Valkey is an in-memory data store used by the cart service for shopping cart information.

They have different responsibilities and should not be treated as interchangeable databases.

Q33. What is the difference between HTTP APIs and gRPC?

Answer:

REST-style HTTP APIs commonly use JSON for exchanging data.

gRPC is a remote procedure call framework that typically uses HTTP/2 and Protocol Buffers.

Our application uses both HTTP-based communication and gRPC.

gRPC itself uses HTTP, so they are not mutually exclusive protocols.

Q34. What is service discovery in Docker?

Answer:

Containers connected to the same Docker Compose network can communicate using service names and internal ports.

I avoid hardcoded container IP addresses because they can change when containers are recreated.

Q35. What is a service dependency?

Answer:

A dependency means one service requires another component to perform its functionality.

Examples:

- Cart depends on Valkey.
- Product Catalog depends on PostgreSQL.
- Checkout depends on multiple business services.

If a required dependency fails, the corresponding business functionality may also fail.

6. GitHub Codespaces and Environment Setup

Q36. What is GitHub Codespaces?

Answer:

GitHub Codespaces provides a cloud-hosted development environment where we can access repositories, execute commands, install tools and run applications.

We used Codespaces to run our application in a development environment.

It is not our production hosting environment.

Q37. Why did you choose Codespaces?

Answer:

Initially, our practice environment had limited resources and Docker Compose was unavailable.

We moved to Codespaces because it provided more resources and a working Docker and Compose installation.

Environment selection should depend on workload requirements, access policies and cost.

Q38. What prerequisites are required to run your application?

Answer:

- Supported Linux environment.
- Git.
- Docker Engine.
- Docker Compose.
- Sufficient CPU, memory and disk space.
- Authorized access to container registries.
- Application source code.
- Correct application configuration.

Q39. How do you check CPU, memory and disk space?

Answer:

bash

nproc
free -h
df -h
cat /etc/os-release


Command | Purpose
nproc | Available logical CPU count
free -h | Memory utilization and availability
df -h | Filesystem utilization
cat /etc/os-release | Operating system information

Q40. How do you verify Docker installation?

Answer:

bash

docker --version
docker compose version
docker info


The version commands verify the CLI and Compose plugin.

docker info helps confirm that the Docker client can communicate with the daemon.

Q41. What is port forwarding in Codespaces?

Answer:

The application runs inside a remote development workspace.

Port forwarding allows us to access a service running inside that workspace through a browser.

I keep forwarded ports private by default and share them only according to the organization's access policy.

7. Docker and Docker Compose

Q42. Why did your project use Docker?

Answer:

Our application contains multiple microservices developed using different programming languages and runtime dependencies.

Without containerization, we would need to manage those dependencies directly on each deployment server, increasing operational complexity.

Docker packages the application along with its required runtime, libraries and dependencies into a consistent container image.

It reduces differences between deployment environments and allows us to manage individual microservices independently.

Q43. What is the difference between a Dockerfile, image and container?

Answer:

- Dockerfile: Instructions for building an image.
- Image: Packaged application and dependencies.
- Container: An instance of an image, running or stopped.

mermaid

flowchart LR
    A[Dockerfile] -->|Build| B[Image]
    B -->|Run| C[Container]


In a controlled CI/CD process, we should build an image once and promote the same verified artifact across environments.

Q44. Why does your application contain multiple Dockerfiles?

Answer:

Our application contains multiple services using different technologies.

Each service may require different dependencies, build commands and runtime configurations.

Separate Dockerfiles allow these services to be packaged independently.

Q45. What is Docker Compose?

Answer:

Docker Compose is a tool used to define and manage multi-container applications using YAML configuration files.

We use it to run interconnected application services in our development environment.

bash

docker compose up -d


Q46. Why did you use Docker Compose instead of Kubernetes?

Answer:

Our application contains multiple interconnected services that require their own configuration, networking, storage and startup dependencies.

Docker Compose provides a convenient way to define and manage these services through a centralized configuration file.

For a single-host development environment, Compose is relatively easy to operate and troubleshoot.

Using Kubernetes for this specific requirement would introduce additional operational complexity, including cluster management, networking, storage and deployment manifests.

However, if the requirement includes multi-node scheduling, high availability and horizontal scaling across multiple hosts, I would evaluate Kubernetes or a managed platform such as AWS EKS.

Q47. What information does a Compose YAML file contain?

Answer:

A Compose file can define:

- Application services.
- Container images.
- Build instructions.
- Ports.
- Environment variables.
- Networks.
- Volumes.
- Secrets.
- Service dependencies.
- Health checks.
- Resource and restart settings.

Q48. What is the purpose of a .env file?

Answer:

A .env file can provide values used for variable substitution in Compose configuration.

Examples include application ports and image versions.

Sensitive credentials should be managed through approved secret-management mechanisms and must not be committed to Git.

A safe .env.example file can contain placeholders.

Q49. How do you check running and stopped containers?

Answer:

bash

docker ps
docker ps -a
docker compose ps -a


- docker ps shows running containers.
- docker ps -a shows all containers.
- docker compose ps -a shows containers belonging to the Compose project.

Q50. How do you check container logs?

Answer:

bash

docker compose config --services
docker compose logs --since 15m --tail=100 cart
docker compose logs --tail=100 frontend


I confirm actual service names before running commands and avoid sharing sensitive log information.

Q51. How do containers communicate using Docker networks?

Answer:

Containers connected to the same Compose network can communicate using service names and internal ports.

bash

docker network ls
docker network inspect NETWORK_NAME


Backend services should not be exposed publicly unless required and authorized.

Q52. What is the difference between host port and container port?

Answer:

The container port is the port used by the application inside the container.

The published host port allows access through the Docker host.

Example:

yaml

ports:
  - "127.0.0.1:8080:80"


Here, host port 8080 forwards to container port 80 on the local loopback interface.

Q53. What is the difference between docker compose stop and docker compose down?

Answer:

docker compose stop stops containers without removing them.

docker compose down stops and removes the project's containers and non-external networks.

Named volumes are normally retained unless explicitly removed.

I never delete persistent volumes without authorization and a recovery plan.

Q54. What is a container health check?

Answer:

A health check tests whether a container's application or dependency satisfies a configured health condition.

A running container is not necessarily a healthy application.

Health checks should be combined with business functionality testing.

Q55. How do you monitor container resource utilization?

Answer:

bash

docker stats --no-stream
top
free -h
df -h


These commands help identify container-level and system-level resource pressure.

For future production monitoring, we plan to configure centralized metrics, alerts and dashboards.

8. Docker and Application Troubleshooting Scenarios

These are recommended investigation and recovery procedures. Treat simulated scenarios as exercises unless they have actually occurred and been verified.

Q56. Your application is not starting because of missing environment variables. How would you investigate?

Answer:

I would first identify whether the application is receiving the expected configuration values.

I would check the Compose configuration, required environment files and service-specific settings.

bash

ls -la
docker compose config --quiet


One issue that can occur during repository imports is that hidden files such as .env are omitted while copying source code.

If a required configuration file is missing, I restore the correct non-secret configuration from the approved version.

Sensitive values must be handled through an appropriate secrets-management mechanism.

Q57. You deployed the application, but some containers are continuously restarting. How would you troubleshoot?

Answer:

I begin by identifying which containers are affected.

bash

docker ps -a


Then I check the logs.

bash

docker logs --tail=100 container-name


I also inspect the container state, restart count and resource consumption.

bash

docker inspect container-name
docker stats --no-stream


Possible causes include:

- Incorrect environment variables.
- Database connectivity issues.
- Missing dependencies.
- Application startup failures.
- Insufficient CPU or memory.
- Failed health checks.

I identify the exact cause before applying a fix.

Q58. A container has exited with code 137. What does it indicate?

Answer:

Exit code 137 generally indicates that the container's main process received a SIGKILL signal.

One common reason is an out-of-memory condition. However, I would not assume memory exhaustion without checking the evidence.

bash

docker inspect \
  --format '{{.State.OOMKilled}}' container-name


I would also check:

bash

free -h
docker stats --no-stream
sudo journalctl -k | grep -Ei 'oom|out of memory'


If memory exhaustion is confirmed, I investigate application memory consumption, container resource limits and available host capacity.

Q59. Your application is consuming excessive CPU and memory. What would you do?

Answer:

I establish whether resource consumption is caused by an individual application service, the host operating system or the overall workload.

At the host level:

bash

top
uptime
free -h


At the container level:

bash

docker stats --no-stream


I review the resource-intensive container's logs, workload patterns and configuration.

I measure and optimize first rather than immediately increasing infrastructure size.

Q60. Your application works inside EC2 or the development environment but is not accessible from the browser. How would you investigate?

Answer:

First, I verify application availability directly from the host.

bash

curl -I http://localhost:8080


Then I check whether Docker has published the required port and whether the application is listening correctly.

bash

docker ps
sudo ss -lntp


After that, I investigate the external access path, including security groups, network ACLs, routing, load balancer configuration or port forwarding.

I do not immediately expose the application port to the entire internet.

Q61. All containers are running, but the website is inaccessible. What will you check?

Answer:

I investigate the request path layer by layer:

1. Container status and health.
2. Published application ports.
3. Local endpoint response.
4. Frontend proxy logs.
5. Frontend application logs.
6. Network access and DNS.
7. TLS or port forwarding.
8. External browser accessibility.

bash

docker compose ps -a
ss -lntp
docker compose logs --since 15m --tail=100 frontend-proxy
docker compose logs --since 15m --tail=100 frontend


Q62. The website opens, but users cannot add products to their cart. How will you troubleshoot?

Answer:

Since the website is accessible, I focus on the cart request flow.

mermaid

flowchart TD
    A[Reproduce Cart Failure] --> B[Check Frontend]
    B --> C[Check Cart Service]
    C --> D[Check Valkey Dependency]
    D --> E[Check Network and Configuration]
    E --> F[Identify Cause]
    F --> G[Approved Recovery]
    G --> H[Verify Cart Functionality]


I inspect frontend and cart logs, identify the actual cache service, verify its health and investigate connectivity.

bash

docker compose ps -a
docker compose logs --since 15m --tail=100 frontend
docker compose logs --since 15m --tail=100 cart


After applying the least disruptive approved fix, I verify that cart functionality works.

I avoid restarting the entire application unnecessarily.

Q63. Deployment fails because a port is already in use. What will you do?

Answer:

I identify which process or container is using the required port.

bash

sudo ss -lntp
docker ps


I verify the purpose and ownership of the existing application.

In an isolated lab, I can configure an available host port if the application supports it.

In production, I coordinate the change with the responsible team.

I never terminate an unknown process just to free a port.

Q64. Two containers are running but cannot communicate. What will you investigate?

Answer:

I verify:

- Docker network membership.
- Service hostname.
- DNS resolution.
- Internal application port.
- Application health.
- Network restrictions.
- Connection configuration.

bash

docker network ls
docker network inspect NETWORK_NAME


For gRPC services, I use a compatible diagnostic client or configured health endpoint.

I correct the intended network path rather than making backend services publicly accessible.

Q65. Your database container was recreated and all data is missing. What could be the issue?

Answer:

The first thing I investigate is whether persistent storage was configured correctly.

If database files were stored inside the container's writable filesystem, removing the container could result in data loss.

Another possibility is that the recreated container is using a different volume.

bash

docker volume ls
docker inspect database-container


For database workloads, I ensure the required data directory is mapped to persistent storage.

Persistent volumes protect against container replacement but do not protect against every type of data loss. A proper backup and recovery process is also necessary.

Q66. HTTP 200 is returned, but the application is not fully functional. Why?

Answer:

HTTP 200 only confirms that the particular HTTP request succeeded.

The homepage may return HTTP 200 while cart or checkout functionality is unavailable.

Therefore, I also verify container health, service dependencies, logs, business functionality and available metrics and traces.

9. AWS Cloud Infrastructure and Security

Q67. How would you design AWS infrastructure for your microservices application?

Answer:

I would start by understanding the application workload, availability requirements, environment purpose, security requirements and budget.

For a controlled development environment, I would provision:

- A dedicated VPC.
- Appropriate subnets and route tables.
- An Internet Gateway or approved NAT connectivity where required.
- An appropriately sized EC2 instance.
- Security groups.
- IAM roles.
- AWS Systems Manager access.
- Docker and Docker Compose.

Application services would communicate internally over Docker networks.

For production, I would evaluate private application subnets, load balancing, multiple availability zones, managed databases, centralized monitoring and automated deployment mechanisms.

Q68. How do you decide the EC2 instance type?

Answer:

I select the instance type based on workload characteristics rather than choosing one only because it is inexpensive.

I consider CPU, memory, concurrent users, storage requirements and sustained performance.

For a microservices application, I also consider the combined resource consumption of all services and their dependencies.

I prefer starting with an appropriately sized instance, monitoring actual resource utilization and then right-sizing the infrastructure.

Q69. Your EC2 instance cannot access the internet. How would you troubleshoot?

Answer:

I investigate connectivity in layers.

First, I check the IP configuration and intended network architecture.

Next, I verify the subnet route table and whether the required Internet Gateway or NAT path is configured.

I also check security group outbound rules, network ACLs and DNS resolution.

At the operating-system level:

bash

ip addr
ip route
getent hosts github.com
curl -I https://github.com


For an EC2 instance in a public subnet using an Internet Gateway for IPv4 connectivity, I verify that it has a public IPv4 address and that its subnet is associated with the correct route table.

Q70. How would you access an EC2 instance without opening inbound SSH?

Answer:

I would use AWS Systems Manager Session Manager.

It allows authorized engineers to establish administrative sessions without opening inbound SSH ports.

For application access, I would use SSM port forwarding.

mermaid

flowchart TD
    U[Local Browser - localhost:8080] --> S[Authenticated SSM Tunnel]
    S --> E[EC2 - Application Port 8080]


The EC2 instance requires an appropriate IAM role, a functioning SSM Agent and connectivity to the required AWS endpoints.

The engineer also needs individual IAM permissions to access the target instance.

Q71. How do you manage access when multiple engineers use the same AWS account?

Answer:

I never recommend sharing root account credentials or common administrator credentials.

I provide individual identities, preferably through IAM Identity Center, and organize permissions according to responsibilities.

I follow least privilege, review permissions periodically and remove unnecessary access.

For applications running on EC2, I prefer IAM roles rather than permanent access keys stored on the server.

Q72. Your security team does not allow inbound SSH or application ports. How would you access the application?

Answer:

I use Systems Manager Session Manager for administrative access and SSM port forwarding for authorized application testing.

This avoids unnecessary inbound network exposure.

For public application access, I would use an approved load balancer and controlled ingress architecture if required by the business.

Q73. A developer accidentally pushed a sensitive access token into GitHub. What would you do?

Answer:

I would treat it as a security incident.

My first action would be to revoke or rotate the exposed credential because removing it from the latest file version does not remove it from Git history.

I would notify the responsible security or technical team and investigate whether the credential was used unexpectedly.

After that, I would coordinate an approved cleanup of repository history if required.

To prevent similar incidents, I would introduce secret scanning, appropriate repository configuration and controlled secrets management.

Q74. How do you ensure an EC2 instance is secure?

Answer:

I would implement:

- Least-privilege IAM roles.
- Restricted security groups.
- No unnecessary inbound SSH access.
- Systems Manager access.
- OS and package patching.
- Secure secret management.
- Disk encryption.
- CloudTrail auditing.
- Appropriate monitoring and alerts.

I would also ensure that backend services and databases are not publicly exposed unnecessarily.

10. Deployment Validation, Rollback and Incident Management

Q75. How do you ensure a deployment is successful before handing it over to QA?

Answer:

I perform deployment validation at multiple levels.

First, I verify infrastructure health and available resources.

Then I check container status, application logs and required service connectivity.

bash

docker compose ps -a
docker compose logs --tail=100
docker stats --no-stream


After that, I verify application availability.

bash

curl -I http://localhost:8080


However, an HTTP 200 response only confirms that the endpoint is responding.

I also perform functional smoke testing, including product browsing, adding products to the cart and completing a demo checkout.

Once acceptance criteria are satisfied, I document the validation results and hand over the environment to QA.

Q76. A new deployment has failed. How would you perform a rollback?

Answer:

My immediate priority is to limit the impact and restore application availability.

I identify the failed release and the last known working version.

For a containerized application, I prefer redeploying the previously approved image version or digest with its compatible configuration.

If the issue was introduced by a configuration change in Git, I evaluate reverting the relevant commit through the agreed repository workflow.

Before rolling back, I verify whether database schema changes or persistent-data modifications could affect compatibility.

After recovery, I validate application functionality and perform a root cause analysis.

Rollback is a recovery mechanism, not a permanent solution to the underlying problem.

Q77. How would you communicate a critical issue that you haven't resolved yet?

Answer:

I provide a clear and factual status update rather than making assumptions about the root cause.

For example:

"We are currently investigating an application availability issue. The application is experiencing container startup failures, and we are reviewing service logs, infrastructure utilization and recent configuration changes. The root cause has not yet been confirmed. I will provide the next update after completing the initial investigation."

I also explain the known business impact and whether a rollback or temporary mitigation is available.

Q78. What is RCA?

Answer:

RCA stands for Root Cause Analysis.

It is the process of identifying the underlying cause of an incident and defining actions to reduce recurrence.

A good RCA includes:

- Incident summary.
- Business impact.
- Timeline.
- Investigation evidence.
- Confirmed root cause.
- Recovery actions.
- Verification.
- Preventive actions.

Q79. You resolved an application issue. What will you document?

Answer:

I update the Jira ticket with the impact, investigation, mitigation, verification and remaining actions.

For significant incidents, I prepare a blameless RCA or post-incident review in Confluence.

I ensure that conclusions are based on actual evidence rather than assumptions.

Q80. What is the difference between an incident, problem and change?

Answer:

- Incident: An unplanned interruption or reduction in service quality.
- Problem: The underlying cause or potential cause of one or more incidents.
- Change: An addition, modification or removal that may affect a service or infrastructure.

Incident management restores service, problem management reduces recurrence, and change management controls modifications.

11. AWS Cost Optimization

Q81. How do you manage AWS infrastructure costs?

Answer:

I start by ensuring that infrastructure is sized according to actual workload requirements.

I avoid overprovisioning development environments and regularly review CPU, memory and storage utilization.

For non-production environments, I evaluate stopping unused instances outside working hours and removing resources that are no longer required.

I also review retained EBS volumes, snapshots, public IP addresses and other chargeable resources.

Additionally, I prefer tagging resources based on project, environment and ownership so that costs can be identified and attributed correctly.

Where appropriate, I configure AWS Budget alerts to identify unexpected spending.

Q82. How would you reduce the cost of a microservices development environment?

Answer:

I would:

- Right-size EC2 instances.
- Disable unnecessary optional services.
- Stop unused development instances.
- Remove unattached storage after verification.
- Review snapshot retention.
- Use appropriate storage types.
- Monitor cost trends.
- Configure budget alerts.

I would avoid reducing resources below what is necessary for reliable testing.

12. CI/CD, DevSecOps and Future Improvements

Q83. What improvements would you suggest for your current deployment process?

Answer:

I would approach improvements incrementally rather than introducing multiple technologies at the same time.

My first priority would be standardizing deployment configurations and making deployments repeatable.

After that, I would focus on automating build, testing, image validation and deployment.

I would also introduce security scanning, centralized secrets management, monitoring and a controlled rollback mechanism.

Once the application requires higher availability or independent scaling across multiple hosts, I would evaluate a managed orchestration platform such as AWS EKS.

Q84. What stages would you include in a CI/CD pipeline?

Answer:

I would include:

1. Source checkout.
2. Code quality checks.
3. Unit tests.
4. Dependency and secret scanning.
5. Docker image build.
6. Container image vulnerability scanning.
7. Image publishing to a container registry.
8. Deployment to the target environment.
9. Smoke testing.
10. Deployment verification.

mermaid

flowchart TD
    A[GitHub Commit] --> B[Source Checkout]
    B --> C[Code Quality and Tests]
    C --> D[Security Scanning]
    D --> E[Docker Image Build]
    E --> F[Image Vulnerability Scan]
    F --> G[Push to Registry]
    G --> H[Deployment]
    H --> I[Smoke Testing]
    I --> J[Release Verification]


Q85. What is DevSecOps?

Answer:

DevSecOps integrates security practices into the software development and delivery lifecycle.

Instead of performing security checks only at the end, we include them throughout the development and deployment process.

Examples include:

- Secret scanning.
- Dependency vulnerability scanning.
- Container image scanning.
- Infrastructure configuration scanning.
- Least-privilege access.
- Secure artifact management.

Q86. What is the difference between Docker Compose and Kubernetes?

Answer:

Docker Compose is primarily used to define and manage multi-container applications, commonly on a single host.

Kubernetes is a container orchestration platform designed to manage containerized workloads across a cluster.

Kubernetes provides capabilities such as:

- Scheduling.
- Self-healing.
- Horizontal scaling.
- Service discovery.
- Rolling updates.
- Declarative deployment management.

The appropriate choice depends on availability, scalability and operational requirements.

Q87. When would you migrate this application to Kubernetes?

Answer:

I would evaluate Kubernetes when the application requires multi-node scheduling, automated recovery, horizontal scaling, high availability and more advanced deployment management.

For an AWS implementation, I would evaluate EKS.

I would also consider whether the operational complexity and cost are justified by the actual requirements.

Q88. How would you monitor this application?

Answer:

I would implement centralized observability using metrics, logs and distributed traces.

Metrics help monitor CPU, memory, request rates, error rates and latency.

Logs help investigate individual service failures.

Distributed tracing helps identify the service responsible for slow or failed requests across multiple microservices.

For the Astronomy Shop application, OpenTelemetry provides a useful foundation for understanding distributed request flows.

13. Important Interview Questions for Four Years of Experience

These questions help demonstrate technical ownership and practical troubleshooting ability.

Q89. How do you approach an unfamiliar technical issue?

Answer:

I first understand the reported symptoms and business impact.

Then I collect evidence from application logs, infrastructure metrics and configuration.

I isolate the affected component, identify possible causes and validate each assumption.

After identifying the cause, I apply the least disruptive approved fix and verify the result.

I document the findings and preventive actions.

Q90. What would you do if a deployment failed during a critical release?

Answer:

I would assess the impact and communicate with the release team.

I would identify whether the issue is related to the application, configuration, infrastructure or dependencies.

If recovery is not possible within the approved release window, I would recommend rollback to the last known good release.

After service restoration, I would investigate the failure and document the preventive actions.

Q91. How do you handle disagreements with developers?

Answer:

I focus on technical evidence and the agreed requirements rather than personal opinions.

I explain the operational or security impact of the proposed change and discuss alternative solutions.

If a decision affects architecture or production risk, I involve the technical lead or appropriate owner.

Q92. How do you prioritize multiple Jira tickets?

Answer:

I prioritize based on business impact, severity, dependencies, urgency and agreed deadlines.

Production-impacting incidents take priority over routine documentation or non-critical improvements.

I communicate conflicts in priorities to the technical lead rather than silently delaying tasks.

Q93. What is your biggest responsibility as a DevOps Engineer?

Answer:

My responsibility is to help ensure that software can be delivered and operated reliably, securely and consistently.

This involves automation, infrastructure management, deployment validation, monitoring, troubleshooting and collaboration with development and operations teams.

Q94. What would you do if you did not know the answer to an interview question?

Answer:

I would be honest about my current knowledge.

If I had not implemented that technology, I would explain my understanding of the concept and how I would approach learning or implementing it.

I would not claim hands-on experience that I do not have.

14. Current Project Progress

Activity | Status
Project Onboarding | Completed
GitHub Organization Setup | Completed
Application Source Import | Completed
Branching and Pull Request Demonstration | Completed
Codespaces Environment Setup | Completed
Local Application Deployment | Successful as reported by the team
Application Architecture Verification | Pending practical verification
Incident Simulation and RCA | Planned
CI/CD Implementation | Upcoming
Security Scanning | Upcoming
AWS Deployment | Upcoming
Kubernetes Deployment | Upcoming
Production Monitoring | Upcoming

15. Student Practical Assessment

- [ ]Explain the project without reading notes.
- [ ]Explain the complete Jira-to-PR workflow.
- [ ]Explain the Git branching strategy.
- [ ]Resolve a simulated merge conflict.
- [ ]Explain the application architecture.
- [ ]Identify microservices and dependencies.
- [ ]Verify actual container health and service ports.
- [ ]Investigate CPU and memory utilization.
- [ ]Investigate container logs.
- [ ]Verify an application request flow.
- [ ]Troubleshoot a simulated cart failure.
- [ ]Investigate a container restart.
- [ ]Verify persistent database storage.
- [ ]Perform an approved rollback exercise.
- [ ]Prepare an RCA using verified evidence.
- [ ]Explain AWS networking and EC2 access.
- [ ]Update Jira and Confluence.

16. How to Answer Scenario-Based Interview Questions

Follow this structure:

1. Problem: What was reported?
2. Impact: What functionality was affected?
3. Investigation: What evidence did you collect?
4. Resolution: What approved fix did you apply or propose?
5. Verification: How did you confirm recovery?
6. Prevention: What follow-up actions would reduce recurrence?

If you have not experienced a particular incident, explain:

"I have not encountered this issue in production, but my approach would be..."

Avoid inventing production experience, project results or implementation details.

17. Industry Best Practices

Area | Recommended Practice
Git | Short-lived branches and reviewed pull requests
Branch Protection | Required approvals and automated checks
Credentials | Least privilege and secure secret management
Automation | Scoped credentials and short-lived identities
CI/CD | Repeatable automated workflows
Artifacts | Build once and promote verified artifacts
Docker | Approved base images and vulnerability scanning
Container Security | Non-root execution where supported
Networking | Expose only required services
Configuration | Version-controlled, reviewed changes
Deployment | Controlled deployment and rollback
Monitoring | Centralized metrics, logs, traces and alerts
Troubleshooting | Evidence-based investigation
Incident Management | Escalation, approved recovery and verification
Documentation | Jira traceability and Confluence knowledge sharing

18. Project References

Internal Project Resources

- GitHub Repository: https://github.com/cloudops-engineering/ecom-devops
- Jira ECD-12: https://abhipraydh96.atlassian.net/browse/ECD-12
- Confluence Architecture: https://abhipraydh96.atlassian.net/wiki/spaces/ECD/pages/1933313

Official Technical Documentation

- OpenTelemetry Astronomy Shop Architecture: https://opentelemetry.io/docs/demo/architecture/
- GitHub Flow: https://docs.github.com/en/get-started/using-github/github-flow
- GitHub Repository Migration: https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository
- Docker Documentation: https://docs.docker.com/
- Docker Compose Installation: https://docs.docker.com/compose/install/linux/
- Docker Compose Startup Order: https://docs.docker.com/compose/how-tos/startup-order/

