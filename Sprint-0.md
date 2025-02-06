# Target Audience and Context (JuanMa)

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

# Interaction Process Description (Sebastian)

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


