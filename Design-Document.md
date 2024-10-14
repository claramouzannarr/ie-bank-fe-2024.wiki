# **Introduction**

IE Bank Corp is currently upgrading its bank account management system to enhance functionality and improve user experience. This software upgrade is being developed to meet new business requirements and ensure better application performance through User Acceptance Testing (UAT) before production deployment.

**Why the software is being developed:**
* Addressing new business requirements from IE Bank Corp's analysts.
* Enhancing account management functionalities and user experience.

**Key Features:**
* Homepage at root URL for easier navigation.
* New 'Country' field added to account creation process.
* Integration of Azure Application Insights for improved monitoring.

**Objectives:**
* Ensure accuracy in bank account records by collecting more comprehensive data.
* Improve the maintainability of the software by addressing technical debt.
* Deploy and test the software in UAT to minimize production issues.

# Assumptions and Constrains

## Assumptions

**Availability of a stable hardware and software platform:**
* The application will be developed and deployed on Azure infrastructure with the assumption that all Azure services (App Services, Azure * * * PostgreSQL, and Application Insights) will be available and functioning as expected.
* It is assumed that the development environments (local, UAT, and production) will remain consistent and accessible throughout the project.

**Developments in technology:**
* No significant changes in the core technologies used (Node.js, Python, Flask, SQLAlchemy, and Vue.js) are expected during the development lifecycle.
* Any updates or patches to these technologies will be backward compatible and will not cause disruptions to the project’s progress or system performance.

**Availability of personnel:**
* It is assumed that key project personnel, including developers, business analysts, testers, and the IT director, will remain available throughout the project timeline to provide input and feedback.
* Any changes in staffing or unavailability of critical personnel might affect project timelines and deliverables.

**Availability of specific equipment:**
* Development and deployment of the application assume the availability of necessary hardware (e.g., developer machines, cloud infrastructure resources) and software tools (e.g., Visual Studio Code, GitHub, Azure CLI).

* Any delays in the procurement or availability of these tools could result in project delays or changes in the project scope.

**Access to external services:**
* Continuous and uninterrupted access to GitHub for code repositories, workflows, and version control is assumed.
* External APIs or third-party services (if required) are assumed to be available throughout the development and deployment phases.

## Constraints

The development of the IE Bank Corp bank account management system is subject to several key constraints that limit the available design alternatives. These constraints are critical to the successful completion of the project and must be adhered to throughout the development process.

**Standards Imposed on the Solution**
* The system must comply with Azure cloud infrastructure standards, specifically adhering to Azure App Services, Azure PostgreSQL, and Application Insights for monitoring.
* Encryption standards must be strictly followed, ensuring that sensitive financial information is encrypted both at rest and in transit using industry-standard protocols (e.g., HTTPS for secure communications).

**Schedule**
* Development Timeline: The project has a 6-month timeline, starting from the initial development phase to the full deployment in the production environment. This includes the following key milestones:
   * Month 1-2: Frontend and backend development, ensuring the core functionalities (homepage, account creation with country field) are implemented.
   * Month 3: User Acceptance Testing (UAT) setup and integration with Azure.
   * Month 4: Internal testing, bug fixes, and security audits.
   * Month 5: UAT phase where business analysts will test the application.
   * Month 6: Final adjustments based on UAT feedback, followed by production deployment.
Note: Delays in any of these stages may affect the overall release schedule, with no additional time allocated for extensions.

**Budget**
* Total Budget: The project has a total allocated budget of $100,000 for the development and deployment of the bank account management system. The breakdown includes:
   * Azure Cloud Services: Approximately $30,000 is allocated for Azure services, including App Services, Azure PostgreSQL, and Application Insights for monitoring.
   * Development Resources: $50,000 is allocated for developer salaries, split across frontend, backend, and infrastructure teams.
   * Testing and QA: $10,000 is reserved for testing and quality assurance, including automated testing tools and UAT.
   * Contingency: A $10,000 contingency fund is reserved for any unforeseen expenses (e.g., additional cloud resources or unexpected security audits).
The budget cannot be exceeded, and all development must be completed within these financial constraints. Overspending could jeopardize the project's completion.

**Preferred Software Programming Language(s)**
The application must be developed using:
* Frontend: Vue.js for building the user interface.
* Backend: Python with Flask for RESTful API development.
* Database: SQLAlchemy ORM with Azure PostgreSQL for database management.
* No other programming languages will be considered to ensure compatibility and maintainability across the system.

**Required Development Tools**
The following tools are required for development:
* Visual Studio Code (VSCode): The primary Integrated Development Environment (IDE) for all developers.
* GitHub: For version control and GitHub Actions for continuous integration/continuous deployment (CI/CD) pipelines.
* Azure CLI: For managing and deploying cloud resources to Azure.
* Node.js and NPM: For managing frontend dependencies and building the application.
* pytest for backend testing and Jest for frontend testing.
These tools are non-negotiable as they are essential to maintain consistency across all development environments.

**Handling of Security Requirements**
* Azure Security Services: The application will utilize Azure’s built-in security features such as Azure Key Vault for managing secrets and * * * Azure AD (Active Directory) for user identity management.
* Penetration Testing: The project includes a mandatory penetration test during the final stages of UAT to identify and mitigate any security vulnerabilities before the application is deployed to production.

**Additional security requirements for best practices: **
* Encryption: All sensitive data, particularly banking information, must be encrypted using AES-256 encryption at rest and TLS 1.2/1.3 for data in transit.
* Authentication and Authorization: Secure protocols such as OAuth 2.0 or JWT (JSON Web Tokens) must be used for user authentication and authorization.

**Potential Risks**
* Technological advancements: The project assumes no major version upgrades or deprecations of core technologies (e.g., Vue.js, Python, or SQLAlchemy) during development. Any significant updates could introduce risks of incompatibility or require reworking parts of the system, impacting both the schedule and budget.
* Resource availability: Unavailability of key personnel or necessary resources such as Azure infrastructure during critical phases could cause project delays. Backup personnel or resources should be identified early to mitigate this risk.
* Cost overruns: Any unexpected increases in the cost of Azure services or additional resource needs beyond the allocated $100,000 budget could halt project development. This risk will be mitigated by close monitoring of Azure usage and budget reserves.

**Policy and Regulation**
* The application must comply with:
* GDPR for any data related to European Union customers, ensuring appropriate data protection and privacy measures are in place.
* PCI DSS for processing any banking-related information, ensuring secure transactions and data storage.
* KYC and AML regulations (Know Your Customer and Anti-Money Laundering) in the regions where the bank operates, ensuring that all financial services meet local compliance requirements.

# General system Description 

## System context

The IE Bank Corp bank account management system is composed of **three key components**:
* Frontend: The user interface is developed using Vue.js and hosted in the frontend repository here. It provides features such as account creation, submission of account details (including the new 'Country' field), and displays the homepage. The frontend communicates with the backend via RESTful API calls.
* Backend: The backend, developed using Python (Flask), handles the business logic and API endpoints. It is responsible for processing requests from the frontend, interacting with the database, and managing data flows. The backend code is located in the repository here https://github.com/claramouzannarr/ie-bank-be-2024.git. 
* Database: The system uses Azure PostgreSQL to store bank account data, including the new 'Country' field added as part of the new requirements. The backend interacts with the database using SQLAlchemy ORM.

**Component Interfaces:**
* Frontend-Backend Interface: The frontend communicates with the backend over HTTP/HTTPS via RESTful API requests. The API endpoints allow users to create accounts, submit data, and retrieve bank account information.
* Backend-Database Interface: The backend communicates with the Azure PostgreSQL database using SQLAlchemy, ensuring seamless handling of CRUD operations on bank account data.

## Infrastructure Architecture design

<img width="581" alt="Screenshot 2024-10-14 at 15 34 05" src="https://github.com/user-attachments/assets/e325c04c-a7ec-40ec-ac8c-abb0c3405f0f">

This diagram represents the infrastructure architecture design of the IE Bank Corp bank account management system, hosted on Azure. The system is deployed across three environments: Development, User Acceptance Testing (UAT), and Production, with similar architecture across these environments to ensure consistency in testing and deployment.

**Components:**

**1. Frontend (Azure App Service):**
> * The frontend is a Vue.js application hosted on Azure App Service.
> * It handles all user interactions, including bank account creation and management.
> * Communication between the frontend and backend occurs over HTTPS, ensuring secure data transmission.

**2. Backend (Azure App Service):**
> * The backend is a Python Flask application also hosted on Azure App Service.
> * It manages business logic, processes incoming requests from the frontend, and interacts with the database for data retrieval and storage.
> * Azure Key Vault provides secure credentials to the backend for database access.

**3. Azure PostgreSQL (Database):**
> * Azure PostgreSQL is used to store all the bank account-related data, including the new 'Country' field.
> * The backend communicates with the database over a secure connection, using SQLAlchemy as the ORM to perform CRUD operations.
> * Automated backups and high availability configurations are enabled to ensure data resilience.

**4. Azure Application Insights (Monitoring):**
> * Both the frontend and backend are monitored using Azure Application Insights.
> * This service tracks performance metrics, error logs, and provides real-time diagnostics to ensure system reliability.

**5. Azure Active Directory (Authentication):**
> * Azure AD is responsible for managing user authentication and identity verification.
> * The frontend interacts with Azure AD to authenticate users before accessing the backend services.

**6. Azure Key Vault (Secrets Management):**
> * Azure Key Vault securely stores sensitive information such as database connection strings and API keys.
> * The backend retrieves these credentials as needed to interact with the database and other services.

## Environments Design

The proposed system requires three primary environments to ensure smooth development, testing, and production deployment. Each environment serves a different purpose and is composed of specific infrastructure components.

### **1. Local Development Environment**

**Purpose**: This environment is used by developers to build and test new features locally before pushing code to the cloud. It is a simplified setup that allows for quick iteration and debugging without the need for cloud services.

**Components:**
   * **Frontend:** Runs locally on localhost using Vue.js and Node.js.
   * **Backend:** Also runs on localhost, using Python (Flask) for handling API requests and processing business logic.
   * **Database:** A local version of the database, typically SQLite, is used for fast, lightweight data storage during development.
   * **Monitoring:** Minimal monitoring is performed, often through simple console logs or basic local logging systems.

### **2. Cloud Development Environment**

**Purpose:** This environment is used to integrate and test the application in the cloud, replicating the production environment without exposing it to end-users. It helps developers test real-world cloud performance and ensure compatibility between frontend, backend, and database services.

**Components:**
 * **Frontend:** Deployed on Azure App Service, running the Vue.js frontend with auto-scaling configurations similar to production.
 * **Backend:** Deployed on Azure App Service as well, running the Flask API.
 * **DataBase:** Uses Azure PostgreSQL, just like in production, allowing for integration testing.
 * **Monitoring:** Azure Application Insights is enabled to monitor performance and logs, though it may not be as intensive as in production.

### **3. User Acceptance Test (UAT) Environment**

**Purpose:** The UAT environment is where business analysts and testers validate the application before it is deployed to production. It closely mimics the production environment, ensuring any bugs or issues found in UAT can be addressed before the final release.

**Components:**
 * **Frontend:** Hosted on Azure App Service, with full scalability and performance configurations to simulate production usage.
 * **Backend:** Hosted on Azure App Service with identical configurations to production.
 * **Database:** Azure PostgreSQL is used for storing all test data, configured to match the production database setup.
 * **Monitoring:** Full Azure Application Insights is enabled to track any issues or performance degradation during testing.
 * **Security:** Azure AD is used for authentication, ensuring that only authorized testers can access the environment.
 * **Secrets Management:** Azure Key Vault provides secure credentials for the backend to access the database and other services.

## Release Strategy

The release strategy is designed to ensure smooth transitions between the different environments—local development, cloud development, UAT, and production—with minimal disruptions and seamless deployments. This strategy leverages GitHub Actions for Continuous Integration/Continuous Deployment (CI/CD) and Azure Pipelines for cloud resource provisioning.

### **1. Local Development**

**Development Process:** Developers work on feature branches in their local environments. Once a feature is completed, it is committed to a GitHub feature branch.

**GitHub Actions:** Automated testing is triggered by GitHub Actions, running unit tests and lint checks to ensure code quality before merging to the development branch.

### 2. Cloud Development

**Automatic Deployment: **Once the feature passes local testing, a pull request is made to the development branch. Upon approval, the code is automatically deployed to the Cloud Development Environment using GitHub Actions and Azure Pipelines.

**Integration Testing:** In this environment, integration tests are run to validate the interactions between the frontend, backend, and database. Azure Application Insights collects metrics on performance and logs any errors.

### 3. User Acceptance Testing (UAT)

**Pull Request to Main:** After integration testing, a pull request is made to the main branch. Upon approval, the application is automatically deployed to the UAT environment.

**Deployment to UAT:** GitHub Actions handles the deployment to Azure App Service for both the frontend and backend, while the database setup is managed by Azure Pipelines. 

**Testing and Validation:** Business analysts and testers access the application in the UAT environment, using Azure AD for authentication. They test the new features, checking for any bugs or performance issues. Azure Application Insights continues to monitor the system, providing real-time feedback on application performance and any issues.

### 4. Production Release

**Final Merge to Production:** After passing UAT, the feature branch is merged into the production branch.

**Deployment to Production:** Azure Pipelines automatically deploys the frontend and backend to Azure App Service. The Azure PostgreSQL database is used for live data, and Azure Key Vault ensures secure access to sensitive credentials.

**Rollback Plan:** Azure App Service Deployment Slots are used to stage the new release before swapping it into production. This allows for quick rollbacks in case of any issues with the new deployment.

**Monitoring and Performance:** Azure Application Insights provides real-time monitoring of the production environment, alerting the team of any critical issues or performance bottlenecks.

### 5. Rollback Strategy

In the event of a failed deployment in UAT or production, the previous working version of the application is rolled back using Azure App Service Deployment Slots. This ensures minimal downtime and quick recovery from any issues.

# Functional requirements

**Account Management**

**1 - Create Account**
Description: Users must be able to create a bank account.
Input: Users must manually enter their data (full name, country, currency.
Validation: Ensure all entered details are valid.
Output: The user's bank account is created, and a notification of verification is displayed on the screen.
Processing Requirements: Error handling for invalid inputs.

**2 - Delete Account**
Description: Users are able to delete their accounts from the system.
Input: The user selects "delete".
Validation: Ensure the account has been removed from data stores.
Output: A confirmation message and removal of the account from the system.

**3 - Login**
Description: Existing users are able to log into their accounts in the system.
Input: User’s username and password.
Validation: Ensure the user has entered the correct credentials.
Output: The home page of the user account has user details.
Processing Requirements: Error handling for incorrect/unknown credentials.

**4 - User Logout from Session**
Description: The system must allow users to log out of their session.
Input: User pressing the logout button.
Output: The user is logged out, and the session is terminated.
Processing Requirements: Terminate the session and redirect to the general homepage.

**5 - Change Username/Password**
Description: The system allows users to change their password or username.
Input: Manually entered data by user - (email, new password/username).
Validation: Ensure the email exists, the user has a valid account, and the password/username meets requirements.
Output: Confirmation message of the change.
Processing Requirements: Validity checks for email, strong password, and username uniqueness. Error handling for invalid email or weak password/unavailable username.

**6 - Notifications**
Description: The system notifies users with important information (e.g., recent transactions, deposits).
Output: Email notification.
Processing Requirements: Notifications are triggered based on predefined events.

**7 - Two-Factor Authentication**
Description: The system requires two-factor authentication for account login and money transfers.
Input: Verification code entered by the user.
Validation: Ensure the code entered is valid.
Output: The user is allowed to proceed with the action.

**8 - Deposit into Account**
Description: Users can deposit money into their bank accounts.
Input: The user enters the amount to be deposited.
Validation: Ensure the amount is greater than zero.
Output: Account balance is updated, and a confirmation notification is sent via email.
Processing Requirements: Error handling for invalid amounts.

**9 - Transfer Money**
Description: Users can transfer money to other users' accounts.
Input: Amount of money to transfer and recipient details.
Validation: Ensure the user has sufficient funds and the recipient is a valid user.
Output: Updated balances for both accounts and a confirmation message.
Processing Requirements: Ensure the recipient account exists and the sender has sufficient funds. Error handling for insufficient funds or invalid recipient.

**10 - Withdraw from Account**
Description: Users can withdraw money from their bank accounts.
Input: The user enters the amount to withdraw.
Validation: Ensure the amount requested is available in the account and is greater than zero.
Output: Updated account balance and a confirmation message sent via email.
Processing Requirements: Error handling for insufficient funds.

**11 - Add a Limit on Max Transactions per Day**
Description: The system allows users to set a maximum transaction limit per day.
Input: Maximum amount entered by the user.
Validation: Ensure the limit is greater than zero.

**12 - See Transaction History**
Description: The system allows users to see their transaction history with the date, amount, and description.
Input: 'See transaction history' button pressed by the user.
Output: A list of the user's transactions ordered by the latest transaction first.

**13 - Request Money from Another Account**
Description: Users can request money from another user in the same banking system.
Input: User selects the amount and the account from which they are requesting money.
Output: The recipient receives a request notification, and the transaction is completed once the recipient approves the request.

**14 - Create a Savings Account**
Description: The system allows users to create a savings account, separate from their main account.
Input: User selects the option to create a savings account.
Output: A new savings account is created and displayed in the user's list of accounts.

**15 - View Account Details**
Description: Users can view all the information about their account, including the account number, current balance, interest rates, and recent activity.
Input: User selects an account to view.
Output: The system displays the full account details, including transaction history.

**16 - Edit Account Details**
Description: The system allows users to edit their account details, including their country, name, and currency.
Input: The user inputs the changes by selecting the "Edit" button.
Output: The system updates the user's profile with the new details.

**17 - Export/Download Transaction History**
Description: Users can export or download their transaction history as a PDF.
Input: User selects an account and a date range, and chooses to download the transaction history.
Output: The system generates a downloadable file of the transaction history.

**18 - Set Up Automatic Payments**
Description: Users can set up automatic payments for recurring bills (e.g., rent, utilities).
Input: User selects an account, sets the recipient, amount, and schedule.
Output: The system processes payments on set dates and notifies the user after completion.

**19 - Lock/Unlock Card**
Description: Users can temporarily lock or unlock their bank card.
Input: User selects the card to lock/unlock.
Output: Card is locked, preventing transactions, or unlocked to allow transactions, with user notification.

**20 - Session Time-out**
Description: After 30 minutes of inactivity, the session ends, the user is logged out, and a "session timeout" message is displayed.
Input: No input for 30 minutes.
Output: User is logged out of the account and the session-timeout message is displayed.

> **Traceability Matrix**

<img width="599" alt="Screenshot 2024-10-14 at 18 14 00" src="https://github.com/user-attachments/assets/633f2f4a-3d4f-4304-9e46-66f56b44d141">

# Non-functional requirements

## Security

The security of the IE Bank Corp bank account management system is critical to ensure the confidentiality, integrity, and availability of sensitive banking data. The following are the five key non-functional security requirements that apply across all environments: local development, cloud development, UAT, and production.

**1. NFR1: HTTPS and SSL/TLS Encryption**
* Requirement:All communications between the frontend, backend, and database must be encrypted using HTTPS with SSL/TLS certificates. Insecure protocols such as HTTP must be disabled.
* Application: Enabled by configuring Azure App Service to enforce HTTPS and SSL/TLS encryption for all connections.

**2. NFR2: Role-Based Access Control (RBAC)**
* Requirement: Azure Active Directory (AD) will manage user authentication and authorization to ensure that only authorized personnel can access the system, particularly the database and sensitive information.
* Application: RBAC will enforce specific permissions based on user roles, with separate permissions for developers, administrators, and general users.

**3. NFR3: IP Whitelisting**
* Requirement: Network access to the system must be restricted by IP address, only allowing authorized IP ranges to access the backend and database.
* Application: This will be configured via Azure Network Security Groups (NSGs) and Azure Firewall.

**4. NFR4: Azure Key Vault for Secrets Management**
* Requirement: Sensitive data such as API keys, credentials, and encryption keys must be securely stored and managed through Azure Key Vault.
*Application: The system will fetch secrets securely from Azure Key Vault, ensuring that sensitive information is never hardcoded in source code or configuration files.

**5. NFR5: Protection Against Attacks**
* Requirement: The application must be protected against Distributed Denial of Service (DDoS) attacks and unauthorized network access using * Azure DDoS Protection and Azure Firewall.
* Application: Enabled through Azure’s DDoS protection standard to monitor and mitigate network threats in real-time.

## Availability and Reliability 
Availability ensures the system is operational when needed, while reliability ensures that the system operates without failures for a specified period.

**NFR6: Redundancy Across Multiple Regions**
* Requirement: The system must be deployed across multiple Azure regions to ensure redundancy and eliminate single points of failure.
* Application: Use of Azure’s Availability Zones ensures that the system remains operational even if one data center fails.

**NFR7: Automatic Failover**
* Requirement: Automatic failover between regions must be configured to maintain system operations during regional outages.
* Application: Azure App Service will handle failover automatically, and this will be tested monthly through simulated outages.

**NFR8: Monitoring and Alerts**
* Requirement: The system must be continuously monitored to detect performance issues or failures, with alerts sent to the support team within 15 minutes of detection.
* Application: Azure Monitor and Azure Application Insights will be used to monitor system health, performance, and generate real-time alerts.

**NFR9: Daily Backups**
* Requirement: All data must be backed up daily, with backups stored across multiple Azure regions to ensure quick recovery in case of failure.
* Application: Azure Backup will handle automated backups of the PostgreSQL database, with data stored in geo-redundant storage.

**NFR10: Reliability (MTBF and MTTR)**
* Requirement: The system must aim for a Mean Time Between Failures (MTBF) of at least 200 hours and a Mean Time to Repair (MTTR) of no more than 30 minutes to minimize downtime.
* Application: Regular stress testing will verify the system’s ability to handle high loads and recover quickly from failures.

## Recoverability 

Recoverability focuses on the ability of the system to restore operations and minimize data loss after failures or disasters.

**NFR11: Automated Frequent Backups**
* Requirement: The system shall perform automated backups every 30 minutes to ensure minimal data loss during an outage or failure.
* Application: Azure Backup will automatically back up critical data and the database, with data stored in multiple geographic regions.

**NFR12: Recovery Time Objective (RTO)**
* Requirement: The system must be fully restored and operational within 30 minutes after a failure or disaster.
* Application: Azure Site Recovery will be used for rapid failover and disaster recovery.

**NFR13: Geographic Redundancy**
* Requirement: critical data and services must be replicated across multiple Azure regions to ensure quick failover in the event of a regional data center failure.
* Application: Azure PostgreSQL and Azure Blob Storage will ensure data is geo-replicated.

**NFR14: Disaster Recovery Plan (DRP)**
* Requirement: A comprehensive Disaster Recovery Plan (DRP) must be maintained and regularly tested to ensure the system can recover from various failure scenarios.
* Application: Quarterly disaster recovery simulations will be conducted to ensure that the system and personnel are prepared.

**NFR15: Continuous Monitoring of System Health**
* Requirement: Azure Monitor will track system performance and alert administrators immediately if a failure occurs, ensuring swift recovery actions are initiated.
* Application: Monitoring tools will detect system anomalies and generate alerts for immediate corrective actions.

## Business Continuity 

Business continuity ensures that the organization can maintain essential operations and minimize the impact of a disaster.

**NFR16: Geographically Distributed Backups**
* Requirement: Account and transaction data must be backed up in multiple data centers located in different regions to protect against localized disasters.
* Application: Azure PostgreSQL will replicate data across regions, and Azure Blob Storage will store backups in different locations.

**NFR17: Load Balancing and Failover Servers**
* Requirement: The system must include redundant servers and load balancers to automatically route traffic to operational components if a failure occurs.
* Application: Azure Load Balancer and failover servers will handle traffic routing during disruptions.

**NFR18: Regular Disaster Recovery Drills**
* Requirement: Disaster recovery drills must be conducted quarterly to test the effectiveness of recovery plans and ensure staff is trained in their roles.
* Application: Simulated failovers and drills will be managed through Azure Disaster Recovery tools.

**NFR19: Communication Plan During Disasters**
* Requirement: A clear communication plan must be in place to notify users about ongoing issues, recovery timelines, and alternative ways to access services during a disaster.
* Application: Real-time notifications will be sent to users via email or SMS using Azure Communication Services.

**NFR20: Service Level Agreements (SLAs)**
* Requirement: The system must meet defined SLAs, ensuring 99.9% uptime and recovery times of less than 30 minutes for critical failures.
* Application: SLAs will be enforced through Azure’s uptime guarantees and regularly tested.

## Cost Management

Cost management aims to plan and control the budget for cloud resources without compromising performance or availability.

**NFR21: Cost Monitoring and Alerts**
* Requirement: The system must track all cloud resource costs and alert administrators when monthly spending exceeds €1,000.
* Application: Managed through Azure Cost Management with detailed cost breakdowns and alerts.

**NFR22: Reserved Instances**
* Requirement: The system must utilize Reserved Instances for key resources to reduce overall costs by up to 70% compared to on-demand pricing.
* Application: Reserved instances will be purchased for Azure PostgreSQL and App Services.

**NFR23: Auto-Scaling for Cost Optimization**
* Requirement: The system must auto-scale resources up or down based on user load to avoid over-provisioning during low-demand periods.
* Application: Azure’s auto-scaling features will ensure efficient resource usage and minimize costs during low-traffic periods.

**NFR24: API Call Optimization**
* Requirement: Azure Application Insights API calls must be optimized to stay within free limits where possible, reducing costs associated with additional API requests.
* Application: Batching API calls and adjusting polling intervals will be used to minimize the number of API requests.

**NFR25: Region-Based Cost Optimization**
* Requirement: The system must utilize less expensive Azure regions (such as Spain) to reduce hosting costs without impacting performance.
* Application: Azure Pricing Calculator will be used to compare costs across regions, ensuring that the most cost-effective options are selected.

## System Maintenance and Support 

System maintenance and support ensure the system runs smoothly with minimal downtime and efficient issue resolution.

**Regular Software Updates**
* Requirement: The system must apply regular software updates and security patches without disrupting user access.
* Application: Updates will be scheduled during off-peak hours and applied automatically using Azure’s update management services.

**Monitoring and Log Management**
* Requirement: The system must use Azure Monitor and Azure Application Insights to track performance, logs, and errors, ensuring rapid

# Software Modeling 

## **Use Case and Sequential model**

**1. Create account**

<img width="805" alt="Screenshot 2024-10-14 at 19 07 50" src="https://github.com/user-attachments/assets/0f915397-1028-44a2-8010-6d2ce966b579">

**2. Edit account**

<img width="805" alt="Screenshot 2024-10-14 at 19 11 02" src="https://github.com/user-attachments/assets/74ccedca-24ef-4f89-bf27-6989a372c1bb">

**3. Delete account**

<img width="809" alt="Screenshot 2024-10-14 at 19 18 26" src="https://github.com/user-attachments/assets/f74636e6-bffa-4bc1-977d-8df740835bd4">

## Entity relationship diagram 

<img width="548" alt="Screenshot 2024-10-14 at 19 34 44" src="https://github.com/user-attachments/assets/1510670e-cf61-44af-ac3f-4b50ef302813">

## Data Flow Diagram 

<img width="553" alt="Screenshot 2024-10-14 at 20 18 20" src="https://github.com/user-attachments/assets/66af036f-dddd-42a4-9dbd-051917ae8ead">

# Software Quality Assurance (SQA) requirements

## Test plan

The testing approach for the Bank Account Management System will include a combination of Functional Testing, Unit Testing, and User Acceptance Testing (UAT). The main goal is to ensure that the system meets both the functional and non-functional requirements, ensuring robustness, security, and usability. We will employ automated testing tools such as Pytest for backend testing and Postman for API testing, as well as manual testing for certain edge cases.

**2. Functional Testing**

Functional Testing will validate that all key system features work correctly as per the system requirements. This includes tests related to account creation, editing, deleting, and viewing.

* **test_get_account:** Validates that a GET request to the /accounts endpoint retrieves the account data successfully. This test checks for a 200 OK response and ensures that the correct account data is returned.

* **test_create_account**:Verifies that a valid POST request to the /accounts endpoint creates a new account and returns a 201 Created response. This ensures that account creation is functioning correctly.

* **test_create_account_missing_fields:** Ensures that if required fields (e.g., account name, country) are missing in the account creation request, the system returns a 400 Bad Request response. This test checks for proper input validation.

* **test_delete_account:** Ensures that when a DELETE request is sent to /accounts/:id, the account is successfully deleted from the system, and a 204 No Content response is returned, confirming account deletion.

* **test_edit_account_name:** Validates that an account’s name can be successfully updated with a PUT request to /accounts/:id, and a 200 OK response is returned.

**3. Unit Testing**

Unit Testing will ensure that individual components of the system, such as models and functions, are working correctly in isolation. These tests focus on the Account model and ensure the correctness of its behavior.

* **test_create_account_model:** Verifies that when an account is created, all required fields (e.g., name, account_number, balance, status, and country) are correctly initialized. The account_number should be auto-generated, the balance should start at zero, and the status should default to "Active".

* **test_account_number_generation:** Ensures that the account_number is a unique 20-digit number.

* **test_account_default_balance:** Verifies that the default balance for a newly created account is 0.0.

* **test_account_status_default: ** Confirms that the default status for a newly created account is Active.

* **test_account_repr**: Verifies that the __repr__ method correctly represents the account's account_number.

**4. User Acceptance Testing (UAT)**

The User Acceptance Testing (UAT) phase will involve real users interacting with the system in an environment that closely resembles production. This phase ensures that the application not only works as expected but also meets user requirements and delivers a satisfactory user experience.

* **UAT for Account Creation:** Users will create new accounts and confirm that the details are correctly stored and displayed.

* **UAT for Account Deletion:** Users will delete accounts and verify that they are removed from the system.

* **UAT for Account Editing: **Users will update account names and ensure that the changes are reflected in the system.

* **Account Viewing:** Users will view a list of accounts and check the correct display of all details, such as balance, status, and account number.

Any bugs, unexpected behaviors, or missing functionalities discovered during UAT will be documented, and the relevant issues will be addressed before deployment.

**5. Tests to Be Performed**

The following tests will be developed and executed as part of the system’s testing process:

**Backend API Tests:**
* test_get_accounts: Validates the /accounts endpoint (GET request).
* test_create_account: Ensures account creation via POST request.
* test_update_account: Tests account editing via PUT request.
* test_delete_account: Ensures account deletion via DELETE request.
* test_dummy_wrong_path: Verifies that the system handles unknown routes and returns a 404 Not Found error.

**Model Unit Tests:**
* test_create_account: Tests the creation of an account object.
* test_account_number_generation: Ensures the account number is unique and properly formatted.
* test_account_default_balance: Verifies that newly created accounts have a default balance of 0.0.
* test_account_status_default: Ensures the status is set to "Active" by default.

**6. Tools Used for Testing**

* Pytest: For automated backend unit and functional testing.
* Postman: For manual testing of the API endpoints and verifying that responses match expectations.
* Jest/Vue Test Utils: For testing frontend components, ensuring UI functionality works as expected.

















