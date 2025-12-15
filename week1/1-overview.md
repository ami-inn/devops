# 1 — Overview: Roles & Responsibilities of DevOps Engineers

This document summarizes the roles involved in building and running software, how DevOps bridges development and operations, common workflows (Waterfall, Agile, DevOps), and the core concepts and tools DevOps engineers work with.

---

## 🔎 Roles involved in building software
- **Programming / Development**
  - Software is programmed by developers in languages like Python, Java, C++, etc.
  - Typically one team per application or feature.
  - Developers produce new functionality, fix bugs, and maintain the codebase.

- **Software Testing**
  - Test new features and existing functionality.
  - Testing is done by developers and dedicated QA engineers.
  - Automated testing is commonly implemented by developers and QA.
  - Once testing is complete, code is deployed to production and released to end users.

- **Release / Delivery**
  - Build the application artifacts, run them on servers, and upgrade existing features.

- **Operations**
  - Run software in production and monitor the application.
  - Ensure high availability, performance, and security with minimal downtime.
  - Handle large traffic and ensure the underlying infrastructure is healthy.

### Example tool/role mapping (illustrative)
 - Development: programming languages, test frameworks, databases, version control
 - Operations: OS (mostly Linux), command line interface, scripting, monitoring tools

---

## 🤝 DevOps culture & role
- Originally a way of working to improve collaboration between development and operations.
- Evolved into a dedicated role and a set of tools and practices around automation and CI/CD.
- DevOps engineers act as intermediaries between development and operations and need knowledge from both sides:
  - Understand development processes and toolchains.
  - Understand operations (monitoring, availability, infra).
  - Build CI/CD pipelines and automate build, test, and deployment processes.
  - Use container tooling (Docker) and orchestration (Kubernetes) to simplify deployments.

---

## 📈 Software development models (comparison)

### Waterfall model
- Traditional sequential phases: requirements → design → implementation → testing → deployment → maintenance
- Rigid, planned upfront, teams work in silos (dev → QA → ops handoffs)
- Long preparation and release cycles, limited feedback loops, many communication gaps

### Agile model
- Iterative and incremental: shorter cycles for development, testing, and deployment
- Features are developed, tested and deployed in smaller increments
- Immediate feedback and faster release cadence (Scrum, Kanban are common implementations)

### DevOps
- Combines business, agile development, and operations to deliver continuous value via CI/CD and automation

---

## ⚙️ DevOps pipelines & concepts
- Typical pipeline: Test → Build → Deploy → Configure → Monitor
- Automate everything where possible

Key concepts and tools:
- Operating systems and infrastructure
- CI/CD systems
- Containers and container orchestration
- Version control (e.g., Git)
- Cloud IaaS (AWS, DigitalOcean, Linode)
- Build tools and artifact repositories
- Infrastructure provisioning and configuration management
- Monitoring, logging, and observability

---

## ☁️ Cloud platforms & billing
- Popular providers: AWS, DigitalOcean, Linode
- Paid services are typically charged based on usage

---

## 📦 Original notes (raw)
The original content is preserved below exactly as it appeared, so nothing is lost.

````
  roles and responsibilities of DevOps engineers

  to built such an application requires all different it roles
  for ex take facebook

  programming
  software is programmed by developers.
  in different languages like python ,java ,c++ etc
  one team per app or per feature
  new functionality is developed by developers
  fix bugs by developers
  maintain code base by developers

  software testing
  test the new features
  test the old code/functionality
  testing is done by developers and dedidcated qa engineers
  automated testing is also done by developers and dedicated qa engineers
  once testing is done the code is deployed to production \
  it will going to release the new feature to the end users

  release of software
  build application
  run on servers
  upgrade existing features

  operations
  run software in production
    monitor the application
    ensure high availability
    ensure performance
    ensure security
    no downtime
    handle huge traffic
    how they check it working fine
    they make suere the underlying infrastructure is working fine

    
    development                     development 
    programming languages           os mostly linux
    test frameworks                  command line interface
    databases                       scripting
    version control                 monitoring tools

devops culture - devops was just a way of working between development and operations team
common language to communicate
became its own role and job
many new concepts and tools were developed around devops

tasks and responsibilities of devops engineers
intermediary between development and operations team
need some know how from both sides
need to understand the development process
need to understand the operations process
building continuous integration and continuous delivery pipelines deployment pipelines
automating the build test and deployment process
docker and kuberenets make this easier

waterfall vs agile vs devops (make this with good diagram)
waterfall model
traditional software development followed waterfall model
sequential phases
requirements design implementation testing deployment maintenance
rigid and inflexible
plan everything upfront
development and operations teams worked in silos
developers code complete application handover to testers
then to operations for deployment 
testing after everything as developed
after test push to operations
huge preperation time

ineefective process
long release cycles
over time new requirements may arise
many places of failure and miscommunication
no fast feedback loop

agile model
iterative and incremental approach
speed of devleopment testing and deplyment cycles
each features gets tested and deployed
immediate feedback 
fast development deployment cycles
scrum and kanban specific implementations

continouous integration and continuous delivery
business agile development devops operations


devlops pipelines
test - build - deploy - configure - monitor
automate everything

the concepts
operations systems
ci/cd
containers
version control
aws cloud laas 
container orchestration
build tools 
infrastructure provisioning
confguration management
artifact repository manager
programming 
monitoring and logging

cloud platforms
aws
digital ocean 
linode

paid services
get charged based on usage
````
