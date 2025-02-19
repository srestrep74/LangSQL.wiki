# Problem Description and Software Solution 
In organizations that manage their inventories through tabular (relational) databases, access to data and information can be a limiting and time-consuming process.

The problem is limiting in the sense that not all members of the inventory management team have the technical capability to directly query the database. This creates barriers that prevent agile and transparent access to critical inventory information, such as stock levels, product movements, merchandise turnover, and consumption trends.
The process is time-consuming because data requests usually must first go through the data analyst. While this professional obtains and processes the requested reports, crucial time is lost that can negatively impact operational and strategic decision-making related to inventory management.

To solve this problem, the creation of an LLM agent is proposed that would allow, through natural language queries, the generation of their SQL language equivalent to access the information contained in the database, generate reports, and provide responses in a quick and precise manner.

The objective is to expand access to crucial information for all members within the organization, facilitating decision-making in inventory management through a more user-friendly, agile, and precise interaction with the data.

For this, a web application is proposed that consists of a graphical interface through which users can make queries, configure alerts, generate reports, and visualize necessary inventory information. Additionally, it will include a backend component that exposes the LLM service, responsible for converting a natural language request into an SQL query to execute against the inventory database.

# Project team and roles

| Name | Role | Institutional Email |
|------|------|-------------------|
| Luisa Maria Alvarez | AI, LLM Integration and Prompting | lmalvarez8@eafit.edu.co |
| Juan Manuel Gomez | Reports and Data | jmgomezp@eafit.edu.co |
| Miguel Ángel Hoyos | Testing, Reviews and Continuous Improvement | mahoyosv@eafit.edu.co |
| Sebastian Restrepo | Architecture and Infrastructure | srestrep74@eafit.edu.co |

# Target Audience and Context 

The Intelligent Agent System for Tabular Data Management is designed to interact with various types of users (especially those without advanced knowledge of tools like SQL) and systems. Below is a description of the types of people who will interact with the system and the software and hardware systems involved.

## User Types
### Inventory Administrators
They are responsible for overseeing inventory, making strategic decisions, and ensuring that stock levels remain optimal. The main interactions an inventory administrator would have with the system include:

- Viewing automatically generated periodic reports.
- Setting thresholds for alerts.
- Performing natural language queries to obtain specific information.
- Receiving alerts in critical situations.

### Data Analysts
These professionals analyze trends, identify patterns, and make recommendations based on inventory data. The main interactions a data analyst would have with the system include:

- Using the agent to generate detailed analyses and visualizations.
- Performing complex queries in natural language.
- Accessing historical data for projections and recommendations.

### Operational Staff
They are responsible for the daily management of inventory, as well as the reception and dispatch of products. The main interactions operational staff would have with the system include:

- Receiving alerts about low-stock products.
- Checking basic information using natural language queries.
- Using the interface to verify the current inventory status.

### Developers
This is the technical team responsible for implementing, maintaining, and continuously improving the system. The main functions of developers include:

- Monitoring system performance and gathering user feedback.
- Developing, testing, and deploying the solution.
- Integrating external systems for proper system operation.

## Software and Hardware Systems
### Software Systems

- **Relational Databases:** Stores the tabular inventory data (e.g., MySQL, PostgreSQL, etc.).
- **Natural Language Model (LLM):** Processes natural language queries and generates contextual responses.
- **User Interface (UI):** A web platform for interacting with the agent (allowing users to access reports, configure alerts, and ask questions in natural language).
- **Report Generation System:** Automates the creation of periodic reports.
- **Alert System:** Monitors inventory in real-time and sends notifications.

### Hardware Systems
- **Servers:** Host the database, LLM model, and user interface.
- **User Devices:** Computers, tablets, or smartphones used to access the web application.
- **Networks:** Internet connection to access the cloud-based system.

## Context Diagram
![image](https://github.com/user-attachments/assets/8b421129-5afe-4f84-be44-a37ff8fe2f60)

# Interaction Process Description 

The **Intelligent Agent System for Tabular Data Management** enables different types of users to interact through an intuitive web interface and a **Natural Language Model (LLM)** that allows inventory queries without requiring SQL knowledge.

## 1. System Access  
Users access the web application from a browser on their devices (computer, tablet, or smartphone). The system verifies credentials and permissions based on the user type. An error message is displayed if authentication fails, and the user can retry access.

## 2. Action Selection  
Once authenticated, users interact with the graphical interface, which allows them to:  

- Perform natural language queries to retrieve specific inventory information.  
- Access pre-generated reports with data analysis.  
- Configure alerts by setting thresholds for automatic notifications.  

## 3. Query Processing (For User-Entered Queries)  
If a user submits a query in natural language (e.g., *"How many products are left in stock?"*), the system processes it as follows:  

1. The request is sent to the backend.  
2. The **Natural Language Model (LLM)** interprets the question and translates it into an SQL query.  
3. The query is executed in the database to retrieve the requested information.  

## 4. Report Generation (For Pre-Generated Reports)  
If the user accesses pre-generated reports, the system:  

- Retrieves historical data.  
- Generates visualizations such as charts, tables, and summaries.  
- Displays the report in the user interface.  

## 5. Alert Configuration & Activation (For Stock Thresholds)  
Users can define minimum inventory thresholds to receive automatic alerts.  

- If stock levels drop below a critical threshold, the system generates an alert and notifies the relevant users.  

## 6. Response & Data Visualization  
The retrieved data—whether from natural language queries or reports—is displayed clearly in the interface. Responses may include:  

- **Text-based answers** with the requested information.  
- **Structured tables** with relevant data.  
- **Charts and visual representations** for better insights.  

## 7. Automatic Notifications (Optional)  
If a critical condition is detected (e.g., low stock), the system sends automatic alerts to relevant users, prompting immediate action.  

## 8. Session Closure or New Interaction  
Users can submit new queries, review additional reports, or modify settings before logging out.

## Process Flow Diagram  
Below is the flowchart illustrating the interaction process:  

![image](https://github.com/user-attachments/assets/e867ce5d-f912-421b-94a9-805125a84c28)

# Glossary

## LangChain
LangChain is a framework for developing applications powered by large language models (LLMs). It provides tools for building chatbots, agents, and other AI-powered applications by integrating various data sources and processing pipelines.

## AI Agent
An AI agent is an autonomous system capable of perceiving its environment, making decisions, and performing actions to achieve specific objectives. In this application, the AI agent processes user queries and generates responses based on predefined logic and data.

## Modular Monolith
A modular monolith is a software architecture where an application is structured into separate, well-defined modules but deployed as a single unit. This approach enhances maintainability and scalability while avoiding the complexity of microservices.

## FastAPI
FastAPI is a modern, high-performance web framework for building APIs with Python. It is based on standard Python type hints and offers automatic validation, asynchronous support, and interactive API documentation.

# Background 

The concept of Text-to-SQL has been explored for several decades, but its development has gained greater relevance with the improvement of deep learning algorithms and language models. Initially, natural query systems relied on predefined rules and pattern-based approaches, making them rigid and poorly scalable. With the rise of machine learning, especially transformer-based models like BERT and GPT, systems have improved their ability to interpret ambiguous queries and generate precise SQL queries.

Currently, there are various platforms and projects that have implemented solutions for users without technical knowledge to access information easily. Some notable examples include:

- __QueryX:__ This tool converts natural language instructions into SQL statements. Although its documentation doesn't show the internal workings, it indicates the low energy consumption required for its operation compared to conventional generative artificial intelligence, suggesting it might use advanced proprietary natural language processing models, which makes this optimization possible. Therefore, the quality and precision of the information depends on the quality of its model and its context understanding.
This tool is designed for users who may have no experience with databases and want to interact with them.

![image](https://github.com/user-attachments/assets/12ca0771-b5fc-4180-a9f1-4d4bee1416aa)
Fuente: [https://github.com/user-attachments/assets/12ca0771-b5fc-4180-a9f1-4d4bee1416aa](https://github.com/user-attachments/assets/12ca0771-b5fc-4180-a9f1-4d4bee1416aa)

- __Text2SQL.ai:__ While this tool serves the same functionality as previously described, it bases its operation on large language models to interpret user inputs and not only create SQL statements but also optimize them. It is compatible with MySQL, PostgreSQL, Oracle, and other databases.
Since the tool allows the inclusion of database schemas, these improve query precision thanks to the specific context between tables and columns provided by the connection.
With more power, it is aimed at developers, data analysts, and professionals looking to streamline SQL query generation, which saves time on manual code writing for these professionals.

![image](https://github.com/user-attachments/assets/5d5e8749-a870-4374-be8c-fc74e133271d)
Fuente: [https://github.com/user-attachments/assets/5d5e8749-a870-4374-be8c-fc74e133271d](https://github.com/user-attachments/assets/5d5e8749-a870-4374-be8c-fc74e133271d)


- __Gemini Assistant:__ This assistant is a functionality provided by Google Cloud which helps users generate SQL queries. It's integrated with tools like Cloud SQL Studio and Spanner, which allows not only creating SQL statements but also their completion and explanation directly in their editor.
Being a tool integrated into the Google Cloud ecosystem, the Gemini assistant has the ability to offer suggestions based on database context and Google's recommended practices.
The tool is oriented towards Google Cloud users seeking assistance in SQL generation and comprehension, which facilitates working with cloud databases.

![image](https://github.com/user-attachments/assets/70fb6b32-0ddb-4720-bb7e-fe6b6739d663)
Fuente: [https://github.com/user-attachments/assets/70fb6b32-0ddb-4720-bb7e-fe6b6739d663](https://github.com/user-attachments/assets/70fb6b32-0ddb-4720-bb7e-fe6b6739d663)


- __SQL-PaLM:__ This is a framework that improves the adaptation of large language models in Text-to-SQL conversion work. It employs techniques such as instruction fine-tuning and few-shot prompting to improve query generation accuracy. It also has the ability to integrate database-specific content and uses test-time selection methods to improve query accuracy, which has shown advances in benchmarks with Spider and BIRD, indicating its high precision.
This tool focuses on researchers and professionals seeking to improve interaction between natural language and databases.

![image](https://github.com/user-attachments/assets/1f3f3d50-2ab9-42f8-89b9-506c41170d29)
Fuente: [https://github.com/user-attachments/assets/1f3f3d50-2ab9-42f8-89b9-506c41170d29](https://github.com/user-attachments/assets/1f3f3d50-2ab9-42f8-89b9-506c41170d29)


All these platforms reflect the growing importance of database interaction and the value of the information they generate, facilitating data access and analysis without requiring advanced SQL knowledge. Their impact lies in reducing the technical barrier between users and data querying, democratizing access to information across various sectors.

Some important challenges and issues these projects seek to solve are:

- The inherent ambiguity of language, due to the multiple ways in which a single query can be interpreted, which makes statement generation difficult along with its precision and contextualization.

- The complexity of database structures, as some tend to have very complex schemas due to multiple relationships between tables and nested data, which can present a challenge for automatic text-to-SQL conversion.

- Overfitting in trained models, which can limit their ability to generalize to new structures or databases.

All these challenges drive the evolution of these tools, encouraging the development of more robust models, better techniques, and hybrid approaches that combine machine learning with the business rules governing the schema.

The differences among these platforms highlight how various approaches can be applied to solve the same problem, each with unique strengths and methodologies. Our solution seeks to enhance inventory management by enabling users to receive real-time inventory alerts based on natural language input. In addition to facilitating intuitive queries, our system allows users to generate and manage reports through voice commands, making the entire process more accessible, efficient, and user-friendly. By leveraging natural language processing and speech recognition, we aim to bridge the gap between complex inventory data and seamless user interaction, empowering businesses to make informed decisions effortlessly.

# Story Mapping
![image](https://github.com/user-attachments/assets/14755c9d-03f2-456f-b7e6-8a131ec4691e)

# Backlog
[Backlog](https://github.com/users/srestrep74/projects/7/views/1)

# Architecture Design
## Scope
The MVP will focus on integrating tabular data with an AI agent powered by an LLM to process natural language queries about inventory. It will include the generation of synthetic data to simulate real inventory scenarios, enabling model training and evaluation. The system will generate reports on stock status, product turnover, consumption trends, and restocking recommendations. It will also feature an alert system to monitor stock levels and detect critical conditions such as low inventory or data anomalies. A user interface will provide access to reports, alert configuration, and real-time interactions with the agent. These functionalities will support informed decision-making and optimize inventory management.

## Non-Functionals

### NF1: Data Encryption
- All user passwords and database credentials must be securely hashed using industry-standard algorithms (e.g., bcrypt with a minimum work factor of 12).

### NF2: Authentication & Authorization
- The system must enforce a maximum of five failed login attempts before temporarily locking the account for 15 minutes.
- Session tokens must expire after 24 hours of inactivity.

### NF3: User Interface
- New users must be able to complete basic queries within five minutes of first use.
- The system must be fully responsive and provide a visually appealing experience on all devices, including smartphones, tablets, and PCs.
- The web application must be compatible with the latest versions of Chrome, Firefox, Safari, and Edge.

### NF4: Error Handling
- Error messages must be clear, actionable, and written in non-technical language.
- When a natural language query fails, the system must suggest corrections or alternative phrasings.

### NF5: Code Quality
- A minimum of 80% test coverage must be maintained for all business logic.
- All code must comply with established linting rules.

### NF6: Documentation
- API documentation must be auto-generated and kept in sync with the codebase using Swagger.
- A README file must be maintained with up-to-date setup and deployment instructions.

### NF7: Testing
- The automated test suite must complete within 10 minutes.
- Integration tests must cover all critical paths.
- End-to-end (E2E) tests must ensure coverage of all main user workflows.

### NF8: Response Time
- Natural language to SQL conversion must be completed within 10 seconds.
- SQL query execution must return results within 10 seconds for 95% of queries.
- Report generation for standard reports must complete within 10 seconds.

## Domain Level
This domain diagram represents the structure of a system that manages users, SQL queries, and alerts. The system allows users to generate SQL queries from natural language prompts, store query history, and configure alerts based on query results.  

## **Entities and Relationships**  

### **1. User (Usuario)**  
Represents a user within the system. Each user has:  
- **`Name`** (*String*) – The user's name.  
- **`Email`** (*String*) – The user's email address.  
- **`Password`** (*String*) – The user's password.  
- **`Credentials`** (*JSON*) – Stores authentication or database access credentials.  
- **`Queries`** (*List of Query*) – A user can create multiple queries.  
- **`Alerts`** (*List of Alert*) – A user can configure multiple alerts.  

➡ **Relationships:**  
- A **one-to-many** relationship with `Query`: A user can generate multiple queries.  
- A **one-to-many** relationship with `Alert`: A user can create multiple alerts.  

### **2. Query (Consulta)**  
Represents an SQL query generated by the system in response to a user's natural language input. Each query contains:  
- **`Creation_date`** (*DateTime*) – The timestamp when the query was created.  
- **`Prompt`** (*String*) – The natural language input used to generate the SQL query.  
- **`Sql_query`** (*String*) – The actual SQL query generated from the prompt.  
- **`Score`** (*Optional Integer, range 1–5*) – A rating assigned to the query (e.g., user feedback).  
- **`Review`** (*Optional String*) – Additional comments or notes on the query.  
- **`User`** (*User*) – The user who created the query.  

➡ **Relationships:**  
- A **many-to-one** relationship with `User`: Each query is associated with a single user.  

### **3. Alert (Alerta)**  
Represents an alert that a user sets up based on an SQL query. Each alert contains:  
- **`Creation_date`** (*DateTime*) – The timestamp when the alert was created.  
- **`Notification_emails`** (*List of Strings*) – A list of email addresses to receive notifications.  
- **`Prompt`** (*String*) – The natural language input describing the alert condition.  
- **`Sql_query`** (*String*) – The SQL query that triggers the alert.  
- **`Expiration_date`** (*DateTime*) – The expiration date of the alert.  
- **`User`** (*User*) – The user who created the alert.  

➡ **Relationships:**  
- A **many-to-one** relationship with `User`: Each alert is associated with a single user.

### Diagram
![image](https://github.com/user-attachments/assets/d596ada6-7b64-41c4-95ef-316d7b5590e2)

### Description
This is an Entity-Relationship Diagram (ERD) representing a warehouse management system. It consists of five entities: Product, Category, WarehouseProduct, Warehouse, and Employee, with the following details:

### 1. Product

- Attributes: `id (PK)`, `name`, `description`, `standard_cost`, `profit`, `price`, and `category_id (FK)`.
- Represents the items stored in warehouses. Each product belongs to a category.

### 2. Category

- Attributes: `id (PK)`, `name`.
- Defines different categories for products.

### 3. WarehouseProduct (junction table)

- Attributes: `id (PK)`, `product_id (FK)`, `warehouse_id (FK)`, `quantity`.
- Represents the many-to-many relationship between **Product** and **Warehouse**, storing information about the quantity of each product in each warehouse.

### 4. Warehouse

- Attributes: `id (PK)`, `region`, `country`, `state`, `city`, `postal_code`, `address`, `name`.
- Store details about each warehouse.

### 5. Employee

- Attributes: `id (PK)`, `name`, `email`, `phone`, `hire_date`, `job_title`, `warehouse_id (FK)`.
- Represents employees working in a specific warehouse.

### Relationships:
- **Product** is linked to **Category** via `category_id (FK)`.
- **WarehouseProduct** links **Product** and **Warehouse**, creating a many-to-many relationship.
- **Employee** is associated with **Warehouse** through `warehouse_id (FK)`.

### Diagram
![image](https://github.com/user-attachments/assets/b0ffabfd-cb22-4f45-bfa7-518a84be87e5)

## Components Description

### **1. Auth (Authentication)**
This component manages user authentication and access control, ensuring secure access to system resources.

- **Features:**
  - **Sign in:** Allows users to log in with their credentials.
  - **Sign up:** Registers new users in the system.
  - **Log out:** Logs out the current user.

- **Interactions:**
  - Provides access to the **Reports**, **Alerts**, and **LLM** subsystems after successful authentication.

### **2. Reports**
This component handles the generation, download, and tracking of system reports. It is essential for providing analytics and exporting data.

- **Features:**
  - **Create:** Generates new reports based on specific data.
  - **Download:** Allows downloading of generated reports.
  - **Track:** Tracks the status or progress of report generation.

- **Interactions:**
  - Requires authentication from **Auth**.
  - Interacts with **LLM** for advanced analytics or synthetic data generation.

### **3. Alerts**
This component allows users to configure and manage custom alerts for specific events or changes within the system.

- **Features:**
  - **Create:** Creates new alerts.
  - **Notify:** Notifies users about important events.
  - **Modify:** Modifies existing alerts.
  - **Delete:** Deletes configured alerts.
  - **Track:** Tracks the history or status of alerts.

- **Interactions:**
  - Requires authentication from **Auth**.
  - Interacts with **LLM** for intelligent analysis and with **Reports** for data-driven alerts.

### **4. LLM (Large Language Model)**
This subsystem implements advanced natural language processing (NLP) and automated analysis capabilities. It enhances system interaction through artificial intelligence.

- **Features:**
  - **Text to SQL:** Translates natural language queries into SQL.
  - **Analyze query result:** Analyzes query results to identify patterns or anomalies.
  - **Rate response:** Evaluates the accuracy of generated responses.
  - **Create synthetic data:** Generates synthetic data for testing or simulations.

- **Interactions:**
  - Receives authentication input from **Auth**.
  - Communicates with **Reports** to enhance report generation and with **Alerts** to provide advanced analysis.

## Components Diagram
![image](https://github.com/user-attachments/assets/0aac9239-271e-4218-98a8-4adda95d9ee7)

## Architecture Diagram
![image](https://github.com/user-attachments/assets/051e2ac9-2d8f-4e39-915b-413087c54b3f)

## Mockup
[https://www.figma.com/proto/nTWrEBIsKrsnVhaMAYWrFa/Untitled?node-id=14-31&p=f&t=w2xYI1KMmbztNyIi-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=14%3A31](https://www.figma.com/proto/nTWrEBIsKrsnVhaMAYWrFa/Untitled?node-id=14-31&p=f&t=w2xYI1KMmbztNyIi-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=14%3A31)

# Evidences
[Evidences](https://eafit-my.sharepoint.com/:f:/g/personal/jmgomezp_eafit_edu_co/EiMZ26LswLFAhGjgY2WN0LsB9LS4Ce9aJ-RTAKbPh9uIhw?e=JcK7XO)

# References
Text2SQL.ai. (n.d.). Convert natural language to SQL queries with AI. Retrieved February 6, 2025, from[ https://www.text2sql.ai](https://www.text2sql.ai/)

Google Cloud. (n.d.). Write SQL with Gemini. Retrieved February 6, 2025, from https://cloud.google.com/sql/docs/mysql/write-sql-gemini
Google Cloud. (n.d.). Write SQL with Gemini (Spanner). Retrieved February 6, 2025, from https://cloud.google.com/spanner/docs/write-sql-gemini

Li, X., Brantley, K., Lee, Y., & Wei, J. (2023). SQL-PaLM: Improving Text-to-SQL with Retrieval Augmented Large Language Models. arXiv. Retrieved February 6, 2025, from[ https://arxiv.org/abs/2306.00739](https://arxiv.org/abs/2306.00739)

QueryX. (n.d.). AI-powered SQL queries with optimized energy consumption. Retrieved February 6, 2025, from[ https://queryx.eu](https://queryx.eu/)