## Introduction

This document constitutes the official user manual for the *Intelligent Inventory Query Platform*, a web-based system developed to simplify and accelerate access to inventory information through natural language queries. The platform addresses a common challenge encountered in organizations that manage their inventories with relational databases: the restricted and often delayed access to critical data by non-technical personnel.

In typical inventory management workflows, access to real-time information often depends on specialized staff capable of writing and executing database queries. This dependency creates communication bottlenecks and delays in decision-making processes. Operational and strategic decisions are frequently hindered by the time required for analysts to generate reports or respond to data requests, which may have a direct impact on efficiency and responsiveness.

To overcome these limitations, the Intelligent Inventory Query Platform enables users to retrieve information by simply formulating questions in natural language. A large language model (LLM) interprets these questions, automatically generates the corresponding SQL queries, executes them against the organization’s inventory database, and returns clear, structured results. This approach democratizes data access across the organization, fostering greater autonomy, transparency, and agility in decision-making.

This manual provides a comprehensive explanation of how to use the platform effectively. It covers its main functionalities, explains the interaction model, and offers guidance through visual examples and step-by-step instructions. The documentation has been designed to accommodate users with varying levels of technical proficiency, ranging from inventory operators to management teams and technical analysts.

## Purpose of the Manual

The primary purpose of this manual is to document the usage and functionality of the platform for its intended end users. It details the features available, explains how to perform key tasks, and supports users in integrating the platform into their daily activities. The manual also serves as a reference guide for onboarding new users and ensuring consistent, efficient use of the system across departments.

By following this documentation, users will gain a clear understanding of how to formulate queries, configure custom alerts, download relevant reports, and interpret the results provided by the application. This ensures that all users can benefit from the platform’s capabilities, regardless of their familiarity with database technologies.

## Scope and Target Audience

This manual is intended for all personnel within the organization who interact with inventory information. It has been designed to assist users from different departments and backgrounds, including:

* Inventory and warehouse staff who need quick access to product availability, stock levels, and historical movements.
* Data analysts who wish to reduce time spent on repetitive queries and focus on more complex analysis.
* Operations and supply chain managers who require timely insights and customizable reports to support strategic decisions.
* Executives and stakeholders who benefit from a simplified interface for accessing high-level data without technical barriers.

The manual assumes only basic familiarity with web applications and does not require any prior experience in SQL or database management.

## System Overview

The platform consists of two primary components: the graphical user interface (frontend) and the backend service powered by a large language model.

The frontend provides a clean and intuitive web interface through which users can input natural language queries, configure alerts, generate reports, and visualize inventory data using tables, charts, or graphs. The design emphasizes ease of use, enabling users to interact with the platform without technical assistance.

The backend is responsible for processing user input, generating the appropriate SQL queries, executing them against the inventory database, and returning the results. It is powered by a domain-specific language model trained to understand inventory-related queries and provide accurate, meaningful responses.

Together, these components enable a seamless experience for users to access, explore, and act on inventory data more efficiently.

## Key Features

The Intelligent Inventory Query Platform offers a wide range of features aimed at improving operational efficiency and data accessibility within the organization. These include:

* Natural language processing to interpret user questions and translate them into executable database queries.
* Automatic SQL generation, allowing users to query the database without knowledge of SQL syntax.
* Customizable report generation with filters based on product categories, time periods, and inventory events.
* Visual data representation through graphs, tables, and other formats to enhance interpretation.
* Alert configuration tools to notify users of critical events, such as low stock levels or unusual consumption patterns.
* A user-centric interface that simplifies access to complex data and supports decision-making at every level of the organization.

This manual will guide users through each of these features in detail, providing the necessary instructions and context to maximize the platform’s value in inventory management.

Here’s a professional, clear, and concise documentation for the **Home** section of LangSQL, written in English (third person) for your GitHub wiki:

## **1. Home Section**  

### **1.1 Overview**  
The **Home** page serves as the landing interface for LangSQL. It provides users with a brief introduction to the platform’s core functionality: converting natural language queries into SQL for seamless database interactions.  

### **1.2 Key Elements**  
The Home section includes the following components:  
1. **Navigation Bar**:  
   - **Home**: Returns to the landing page.  
   - **EN**: Language toggle (English by default).  
   - **Login/Register**: Access to authentication pages.  

2. **Tagline**:  
   - *"Unleash the Power of Natural Language Queries"* highlights the platform’s purpose.  
   - *"Forget SQL, Ask, and LangSQL delivers"* emphasizes the ease of use.  

### **1.3 How to Proceed**  
From the Home page, users can:  
- **Log in** to access query features (if already registered).  
- **Register** to create a new account (required for first-time users).  


### **Screenshot Example**  
![image](https://github.com/user-attachments/assets/3f152fa6-f3bd-4808-a702-88a1f3272249)
*Figure 1: LangSQL Home interface with navigation options and tagline.*  
 
## **2. Login Section**  

### **2.1 Overview**  
The **Login** page allows registered users to access LangSQL’s natural language query features by authenticating with their credentials.  

### **2.2 Key Elements**  
1. **Email Field**:  
   - Pre-filled with the user’s last used email (if cached by the browser).  
   - Supports manual entry (format: `user@example.com`).  

2. **Password Field**:  
   - Masked for security (input appears as `••••••`).  

3. **Actions**:  
   - **Login Button**: Authenticates the user and redirects to the query dashboard.  
   - **Register Link**: Redirects new users to the account creation page.  

### **2.3 How to Proceed**  
1. Enter a valid **email** and **password**.  
2. Click **Login** to access the platform.  
3. If authentication fails, verify credentials or use the *Register now* link to create an account.  

### **Screenshot Example**  
![image](https://github.com/user-attachments/assets/400492e0-51ea-42c9-9747-9e4354c4111e) 
*Figure 2: Login interface with email/password fields and navigation options.*  

## **3. Registration Section**  

### **3.1 Overview**  
The **Registration** page allows new users to create a LangSQL account and configure their database connection for natural language queries.  

### **3.2 Key Elements**  

#### **Step 1: Basic Information**  
1. **Full Name**:  
   - Enter the user’s full name (e.g., `John Doe`).  
2. **Email**:  
   - Provide a valid email address (e.g., `user@example.com`).  
3. **Password**:  
   - Set a secure password (minimum length specified by the system).  
4. **Next Button**:  
   - Proceeds to database configuration.  

#### **Step 2: Database Configuration**  
1. **Database Type**:  
   - Select the database type (e.g., `MySQL`).  
2. **Host**:  
   - Enter the database host address (e.g., `localhost`).  
3. **Port**:  
   - Specify the database port (e.g., `3306` for MySQL).  
4. **Credentials**:  
   - **Database User**: Username with access privileges.  
   - **Database Password**: Associated password.  
5. **Database Name**:  
   - Name of the target database (e.g., `inventory_db`).  
6. **Complete Registration Button**:  
   - Finalizes account creation and database linkage.  

### **3.3 How to Proceed**  
1. Fill in **basic details** (Name, Email, Password) and click **Next**.  
2. Configure **database connection** with accurate credentials.  
3. Click **Complete Registration** to finish.  

### **Screenshot Examples**  
![image](https://github.com/user-attachments/assets/cd213640-db86-4bdb-ac6f-71d2a32789be) 
*Figure 3a: Basic account information form.*  

![image](https://github.com/user-attachments/assets/c2a63b96-80d3-4c3d-bd38-20a9c9f4454e)
*Figure 3b: Database configuration interface.*  

## **4. Query Interface**  

### **4.1 Overview**  
The **Query Interface** is the core feature of LangSQL, allowing authenticated users to submit natural language questions about their connected database and receive instant responses in tabular or text format.  

### **4.2 Navigation & Layout**  
#### **Top Navigation Bar**  
- **Home**: Returns to the dashboard.  
- **Query**: Active chat interface (current section).  
- **Alerts**: Configure data alerts (see [Section 5](#5-alerts-section)).  
- **Reports**: Generate structured reports.  
- **Synthetic Data**: Create mock datasets (if enabled).  
- **Databases**: Manage connected databases.  
- **Configuration**: Adjust user/system settings.  
- **Language Toggle ([EN]/[ ])**: Switch interface language.  

#### **Left Panel - Chat History**  
- Lists all saved chats with timestamps.  
- "Untitled Chat" indicates new/unnamed conversations.  
- Click any chat to resume the conversation.  

#### **Main Panel - Query Workspace**  
1. **Input Field**:  
   - "Type your message..." to submit natural language queries (e.g., *"Show top 5 most expensive products"*).  
2. **Output Display**:  
   - Tables (e.g., product lists with columns like `NAME`, `PRICE`).  
   - System messages (e.g., *"Processing query..."*).  
3. **Usage Counter**:  
   - Tracks queries per session (e.g., *"5 messages/configured"*).  

### **4.3 How to Use**  
1. **Submit a Query**:  
   - Type a question in natural language (e.g., *"List products under $500"*).  
   - Press `Enter` or click the send button.  
2. **View Results**:  
   - Tables auto-generate for structured data.  
   - Hover over results for details.  
3. **Manage Chats**:  
   - Rename chats by clicking the title.  
   - Delete chats via the configuration menu.  

### **Screenshot Examples**  
![image](https://github.com/user-attachments/assets/3223d417-0542-477d-9739-605148a5dc77) 
*Figure 4a: Main query workspace with chat history and input field.*  

## **5. Alerts Section**  

### **5.1 Overview**  
The **Alerts** feature enables users to configure automated notifications based on specific database conditions. When triggered, these alerts can notify users via email .

### **5.2 Key Components**  

#### **Alert Dashboard**  
Displays all configured alerts with:  
- **Condition**: The trigger rule (e.g., "Notify when ≥5 products exist")  
- **Status**: Sent/Pending  
- **Timestamps**:  
  - **Created At**: When the alert was configured  
  - **Expires At**: When the alert will deactivate  
- **Options**: Edit/Delete controls  

#### **Create Alert Interface**  
Accessed via the **+ Create Alert** button:  
1. **Recipients**:  
   - Enter email addresses to notify (multiple allowed)  
2. **Condition**:  
   - Define in natural language (e.g., "When stock < 10 units")  
3. **Expiration**:  
   - Set end date/time (format: DD/MM/YYYY HH:MM)  
4. **Submit Button**:  
   - Saves the alert configuration  

### **5.3 How to Use**  

#### **Creating an Alert**  
1. Navigate to **Alerts** → Click **+ Create Alert**  
2. Fill in:  
   - Notification emails  
   - Condition (e.g., "Notify when price > $100")  
   - Optional expiration date  
3. Click **Submit**  

#### **Managing Alerts**  
- **View Active Alerts**: Listed in chronological order  
- **Edit**: Click the pencil icon next to any alert  
- **Delete**: Click the trash icon  

### **Screenshot Examples**  
![image](https://github.com/user-attachments/assets/3240fd02-38c8-42db-a007-339242c160c1)  
*Figure 5a: List of active alerts with timestamps and conditions.*  

![image](https://github.com/user-attachments/assets/a31ff79f-4936-41d4-be3e-f74f022cd575)
*Figure 5b: Alert configuration interface with input fields.*  

## **6. Reports & Analytics Section**  

### **6.1 Overview**  
The **Reports** feature enables users to generate visual data representations and exportable reports from selected database tables and columns. The system automatically recommends optimal chart types based on data characteristics.

### **6.2 Key Components**  

#### **Data Selection Interface**  
1. **Schema Browser**:  
   - Tree-view of available tables/columns (e.g., `warehouse.region`, `product.price`)  
   - **Refresh Schema**: Updates connection if database changes occur  
2. **Selection Panel**:  
   - Displays chosen tables/columns for analysis  
   - Requires ≥1 column selection to proceed  

#### **Visualization Dashboard**  
- **Automatic Chart Generation**:  
  - *Categorical Data*: Bar charts (e.g., warehouse regions by count)  
  - *Numerical Data*: Histograms (e.g., product quantity distribution)  
- **Key Insights**:  
  - Summary statistics (counts, value ranges)  
  - Interactive filters (hover for details)  

#### **Export Tools**  
- **PDF Export**: Available after chart generation  
- **Data Tables**: Accompany visualizations for raw numbers  

### **6.3 How to Use**  

#### **Generating Reports**  
1. Navigate to **Reports** → **Select Tables and Columns**  
2. Choose data sources (e.g., `warehouse.region` + `warehouseproduct.quantity`)  
3. Click **Generate Charts**  
4. Review auto-created visualizations and insights  

#### **Exporting Reports**  
1. After chart generation, locate the **Export as PDF** button  
2. Configure export settings (layout, included elements)  
3. Download or email the report  

### **Screenshot Examples**  
![image](https://github.com/user-attachments/assets/f79cd3f2-4661-4828-99db-8040b74c243f) 
*Figure 6a: Table/column selection panel with schema browser.*  

![image](https://github.com/user-attachments/assets/5dc3f34e-daf6-4b15-adf6-b2d67e8976d0)
*Figure 6b: Sample bar chart showing warehouse region distribution.*  

![image](https://github.com/user-attachments/assets/346a81c4-c27c-4689-b187-c4f41d597a7b)
*Figure 6c: Automatic histogram for numerical quantity data.*  

## **7. Synthetic Data Generation**  

### **7.1 Overview**  
The **Synthetic Data** tool enables users to create mock datasets that mimic their actual database structure. This feature is particularly useful for:  
- Testing queries without affecting production data  
- Developing reports with sample datasets  
- Training team members on database structure  

### **7.2 Interface Components**  

#### **Schema Display**  
- Shows the complete database schema in JSON format, including:  
  - **Tables** (e.g., `category`, `warehouse`, `product`)  
  - **Columns** with properties (name, type, nullability, keys)  
  - **Foreign key relationships** between tables  

#### **Generation Controls**  
1. **Record Quantity Selector**:  
   - Input field for number of records (multiples of 40, max 400)  
2. **Generate Data Button**:  
   - Creates synthetic datasets based on schema  

### **7.3 How to Use**  

#### **Generating Synthetic Data**  
1. Navigate to **Synthetic Data**  
2. Review the displayed database schema  
3. Enter desired record count (e.g., 40, 80, 120...)  
4. Click **Generate Data**  

#### **Output Behavior**  
- Creates realistic but artificial data that:  
  - Matches column data types (strings, integers, etc.)  
  - Preserves foreign key relationships  
  - Generates plausible values (names, regions, quantities)  

### **Screenshot Examples**  
![image](https://github.com/user-attachments/assets/33cf1045-9791-451d-902e-67dfcdf7a83b) 
*Figure 7a: Database schema visualization in JSON format.*  

### **Limitations**  
- **Maximum 400 records** per generation  
- **No custom value rules** (all data is randomly generated)  
- **Does not overwrite** actual database tables  

## **8. Database Configuration**  

### **8.1 Overview**  
The **Databases** section allows users to:  
- View all connected database instances  
- Designate a primary database for queries  
- Switch between available databases  

### **8.2 Interface Components**  

#### **Database List**  
Displays all configured databases with:  
- **Connection Name**: User-defined identifier (e.g., "product_db")  
- **Host**: Server address and port  
- **User**: Authentication username  
- **Schemas**: Available database schemas  

#### **Management Controls**  
- **Set as Main**: Radio buttons to designate primary database  
- Visual indicator showing current main database  

### **8.3 How to Use**  

#### **Switching Primary Database**  
1. Navigate to **Databases**  
2. Locate desired database in the list  
3. Click **Set as Main**  
4. Confirm the change (if prompted)  

#### **Verification**  
- The interface automatically updates to reflect the new primary database  
- All subsequent queries will use this database until changed  

### **Screenshot Example**  
![image](https://github.com/user-attachments/assets/c51699d4-40e9-4ca1-bf77-e0cd73243825)
*Figure 8: Database selection interface with connection details.*  

## **9. Configuration Section**  

### **9.1 Overview**  
The **Configuration** page enables users to:  
- Add new database connections  
- Modify existing connection parameters  
- Manage authentication credentials  

### **9.2 Interface Components**  

#### **Connection Form**  
1. **Database Type**: Dropdown (MySQL/PostgreSQL)  
2. **Host**: Server address (e.g., `localhost`, `192.168.0.1`)  
3. **Port**: Auto-suggests defaults (MySQL: `3306`, PostgreSQL: `5432`)  
4. **Authentication**:  
   - Username  
   - Password (masked input)  
5. **Database Name**: Target schema name  
6. **Save Configuration**: Stores connection details  

### **9.3 How to Use**  

#### **Adding a New Connection**  
1. Navigate to **Configuration** → **Add New Database Connection**  
2. Complete all fields:  
   - Select database type  
   - Enter host address  
   - Specify port (modify if non-standard)  
   - Provide valid credentials  
   - Define database name  
3. Click **Save Configuration**  

#### **Editing Existing Connections**  
1. Locate connection in [Databases](#8-database-configuration) section  
2. Select "Edit" option  
3. Update necessary fields  
4. Re-save configuration  

### **Screenshot Example**  
![image](https://github.com/user-attachments/assets/5582a013-8f01-4c31-88b0-7b845aa651b9)
*Figure 9: Database connection form with input fields.*  

