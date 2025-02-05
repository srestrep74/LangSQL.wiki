# Interaction Process Description (Sebastian)

The **Intelligent Agent System for Tabular Data Management** enables different types of users to interact through an intuitive web interface and a **Natural Language Model (LLM)** that allows inventory queries without requiring SQL knowledge.

## 1. System Access  
Users access the web application from a browser on their devices (computer, tablet, or smartphone). The system verifies credentials and permissions based on the user type. If authentication fails, an error message is displayed, and the user can retry access.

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


