# **Complete Notes: Platform Engineering, IDP & Backstage**

Technical learning notes | Simple explanations with real-world examples

## **1. What is Platform Engineering?**

**Platform Engineering is the practice of building an internal platform that helps developers develop, test, deploy and manage applications efficiently.**

Instead of every developer independently managing infrastructure, CI/CD pipelines, Kubernetes, security and monitoring, a dedicated platform team provides reusable tools and automated workflows.

**Example:**

Suppose you are developing a Java Spring Boot microservice. You need:

- Git repository.
- Docker image creation.
- CI/CD pipeline.
- Kubernetes deployment.
- Database configuration.
- Logging and monitoring.
- Security and access management.

Platform Engineering provides standardized solutions for these activities.

**Main objective:** Developers should focus more on writing application code rather than spending time managing infrastructure.

## **2. What is IDP (Internal Developer Platform)?**

**IDP is a collection of tools, services, automation and workflows provided internally by an organization to simplify the software development lifecycle.**

Think of IDP as a one-stop platform for developers.

For example, a developer should be able to:

1. Create a new Spring Boot project.
2. Generate a standardized project structure.
3. Create a GitLab repository.
4. Configure CI/CD pipelines.
5. Build and push Docker images.
6. Deploy applications to Kubernetes.
7. Access logs and monitoring.

These activities can be automated through an IDP.

### **Common IDP components**

| Component         | Purpose                            |
| ----------------- | ---------------------------------- |
| Project templates | Create standardized applications   |
| GitLab / GitHub   | Source code management             |
| CI/CD             | Automate build and deployment      |
| Docker            | Containerize applications          |
| Kubernetes        | Container orchestration            |
| Helm              | Manage Kubernetes deployments      |
| Monitoring        | Track application health           |
| Security          | Manage permissions and policies    |
| Documentation     | Centralize technical documentation |

## **3. What is Backstage?**

[Overview Backstage — Spotify e CNCF | by Renata Azevedo | SysAdminas | Medium](https://images.openai.com/static-rsc-4/2uuwKpom-P7Dz29ffdErBndQx8km2zl8Gm_qLUuDeQ3RF2JX90UrxSWDsjzNMCoETmdh9EQxLeJvXqwXnP9_uWBrPyDYHRESte5Nes1KMpK6pAxPNmKaT3WxjoUyrz7C9xd6o4Dz7cp9pi-pqqSONdFXsDOFuA_mtHUUXCnnWWU?purpose=inline)

**Backstage**

Backstage is an open-source developer portal framework originally developed by Spotify.

It provides a centralized interface through which developers can discover and interact with internal developer platform capabilities.

Think of Backstage as the **front door or dashboard of an IDP**.

Developers can use Backstage to:

- Discover all available microservices.
- View service ownership and dependencies.
- Create new projects using templates.
- Access API documentation.
- View CI/CD pipeline information.
- Access deployment and monitoring tools.

[Backstage Software Catalog and Developer Platform](https://images.openai.com/static-rsc-4/Rmi1gBtDAiQ3yD0VveICe_IP8t4cmcGSQdobUafxC85dVw962N8x4kNCOmzyWkDqbkSv8V1oqsuQg3QxFAm5Z9Ze9pjwUgvOc1vXJLJrmQiMPCakyC0ASVlCOBcK1WICfWWjfqt6MV4xCqL0K8-KCXecs8CXeuf0kF_hvqfsQbc?purpose=inline)

[backstage.io](https://backstage.io/demos/?utm_source=chatgpt.com)

### **Important Backstage features**

| Feature            | Explanation                                                   |
| ------------------ | ------------------------------------------------------------- |
| Software Catalog   | Maintains information about microservices, APIs and resources |
| Software Templates | Generates standardized project structures                     |
| TechDocs           | Centralized technical documentation                           |
| Plugins            | Integrates external tools and services                        |
| Kubernetes Plugin  | Displays Kubernetes workload information                      |
| API Explorer       | Helps discover and understand APIs                            |

## **4. Relationship between Platform Engineering, IDP and Backstage**

These three concepts are related but have different meanings.

**Platform Engineering**

Practice / Engineering discipline

Building reusable developer capabilities

**IDP**

Internal Developer Platform

Collection of tools, services and automation

**Backstage**

Developer Portal / Interface

A way to access IDP capabilities

**Important:** Backstage is not the entire IDP. It is one possible component of an IDP. An organization can build an IDP without using Backstage.

## **5. Can we customize Backstage UI?**

**Yes. Backstage is highly customizable.** Organizations are not restricted to its default dashboard or left-side navigation menu.

Since Backstage is React-based, developers can customize its UI according to their organization's branding and design patterns.

### **What can we customize?**

| UI Element | Customization                              |
| ---------- | ------------------------------------------ |
| Sidebar    | Change menu items, icons, order and layout |
| Logo       | Replace default branding with company logo |
| Theme      | Customize colors, fonts and typography     |
| Dashboard  | Build an organization-specific homepage    |
| Navigation | Add, remove or reorganize routes           |
| Header     | Customize search, branding and profile     |
| Components | Create custom React components             |
| Pages      | Build organization-specific pages          |
| Plugins    | Integrate custom business functionality    |

### **Example: Organization-specific Backstage UI**

Instead of the default Backstage sidebar, an organization can create its own navigation:

**ACME Developer Platform**

**WORKSPACE**

Dashboard

Microservices

Pipelines

Deployments

Documentation

**ADMINISTRATION**

Security

Settings

**Welcome, Developer!**

Your engineering workspace

**42 Services**

Registered services

**18 Pipelines**

CI/CD workflows

Illustrative custom developer portal design

## **6. How do we customize Backstage technically?**

Backstage uses React and provides different customization points.

| Requirement          | Technology / Approach              |
| -------------------- | ---------------------------------- |
| UI development       | React                              |
| Styling              | CSS / Material UI                  |
| Theme                | Backstage theme configuration      |
| Navigation           | Navigation components / extensions |
| Homepage             | Home plugin / custom layout        |
| Custom pages         | React components and routes        |
| Custom functionality | Backstage plugins                  |
| Integrations         | Plugin APIs and backend services   |

### **Two UI systems**

Backstage has two UI approaches:

**1. MUI (Material UI)**

- Traditional Backstage component and theming system.
- Uses Material UI components.
- Supports theme customization.

**2. BUI (Backstage UI)**

- Newer Backstage UI component system.
- Provides its own styling and component approach.

The implementation depends on which frontend system and plugins your organization uses.

## **7. Real-world example: Java Microservices**

Suppose your organization has 50 Spring Boot microservices.

### **Without Platform Engineering**

- Every developer configures their own CI/CD pipeline.
- Deployment configurations differ.
- Documentation is scattered.
- Monitoring tools are accessed separately.
- Developers spend time managing infrastructure.

### **With Platform Engineering + IDP + Backstage**

A developer opens Backstage and selects **Create Spring Boot Service**.

[Software Template Configuration | Backstage Software Catalog and Developer Platform](https://images.openai.com/static-rsc-4/8VeIesMRi4YA1tzVoynKHz8Xb2bzFM2wF1IxbNTT0jQCfviK-Agft6yHQQh9X9roiFyzXnkoMJHiblpLGcjpkG7486jJx1nqsk_4hbyARt15TqC4Fn5HhQYir0yb3biQJpHUMZhgHMSi9J3D4J43sY-rAy7EryBeRw2GGjXKcPs?purpose=inline)

[backstage.io](https://backstage.io/docs/features/software-templates/configuration/?utm_source=chatgpt.com)

The platform can automate the following workflow:

1. **Create Spring Boot Project**

   Generate a standardized project structure.
2. **Create GitLab Repository**

   Automatically create a source code repository.
3. **Configure CI/CD**

   Set up automated build and deployment pipelines.
4. **Build Docker Image**

   Package the application into a container.
5. **Push to Container Registry**

   Store the Docker image.
6. **Deploy to Kubernetes**

   Deploy the microservice into the target environment.
7. **Register in Backstage**

   Add the service to the Software Catalog for discovery and management.

The developer can then discover the service and access its documentation, deployment information and monitoring integrations through the portal.

## **8. Difference at a glance**

| Term                 | Meaning                                                     |
| -------------------- | ----------------------------------------------------------- |
| DevOps               | Practices combining development and operations              |
| Platform Engineering | Practice of building reusable developer capabilities        |
| IDP                  | Internal platform containing tools, services and automation |
| Backstage            | Developer portal for accessing IDP capabilities             |

## **9. What should a Java Full-Stack Developer learn?**

A recommended learning sequence:

1. Docker – Containerize Spring Boot applications.
2. Kubernetes – Understand pods, deployments and services.
3. GitLab CI/CD – Automate builds and deployments.
4. Helm – Manage Kubernetes deployments.
5. Backstage – Learn Software Catalog, Software Templates and plugins.
6. React – Understand Backstage UI customization.
7. IDP concepts – Understand self-service infrastructure and developer workflows.

## **10. Final takeaway**

Remember these three definitions:

- **Platform Engineering:** The practice of building reusable infrastructure and developer capabilities.
- **IDP:** The internal platform that provides these capabilities to developers.
- **Backstage:** The customizable developer portal through which developers discover and access these capabilities.

**One important point:** Backstage is not just a ready-made dashboard. It is a customizable framework that organizations can use as the foundation for building their own Internal Developer Platform.

### **Official learning resources**

- [Backstage – What is Backstage?](https://backstage.io/docs/overview/what-is-backstage/?utm_source=chatgpt.com)
- [Software Catalog](https://backstage.io/docs/features/software-catalog/?utm_source=chatgpt.com)
- [Software Templates](https://backstage.io/docs/features/software-templates/?utm_source=chatgpt.com)
- [Backstage UI and theming](https://backstage.io/docs/conf/user-interface/?utm_source=chatgpt.com)

**Interview tip:** If someone asks how Platform Engineering, IDP and Backstage are related, explain: *Platform Engineering is the discipline, IDP is the internal platform built by the platform team, and Backstage is a developer portal that provides a centralized interface to interact with that platform.*