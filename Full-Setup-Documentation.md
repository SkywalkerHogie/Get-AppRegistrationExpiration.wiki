Azure - App Registration Expiration Monitoring and Notifications
Standard Operating Procedure
Prepared by:	Luke Hogan 
Job Title	Tech Lead – PPC
Date:	31-05-2021
Version:	0.1
Status	Draft

 
Document Information
Document Purpose
The purpose of this document is to describe how the monitoring for Azure App Registrations (Service Principals) and notifications are set up.

Intended Audience
The procedures in this document are written for the following audiences who possess different levels of skill and knowledge:
Audience	Skill level
Public & Private Cloud	Intermediate Knowledge of Azure and associated processes. 

Referenced documents
Document Name	Location
	

Document History
Version	Date	Author(s)	Revision Notes
0.1	31-05-2021	Luke Hogan	Initial Draft
Associated Documents
Document Name	Version	Date
		
Contributors to this Design
Initial to show that this document is an accurate reflection of the information provided
Contributor Name	Title	Date	Initials
Luke Hogan	Tech Lead – PPC	31-05-21	LH
Approval
Name	Department	Title	Signature
			
 
Table Of Contents
1. System Information	4
1.1 Application Overview	4
1.2 System Details	4
1.3 Vendor	4
1.4 Version	4
2. Problem Statement	5
3. Solution Design	6
3.1 Solution Architecture	6
4. Solution Setup Instructions	6
4.1 Azure Automation Assets	7
4.2 Azure Automation Account Setup	11
4.3 Azure Monitor Alert	12
5. Solutions to Known Problems/Issues	14

 
1. System Information

1.1 Application Overview
Solution was designed for the purpose of providing the ability to monitor and notify in the event of App Registration\Service Principal Name (SPN) secret key or certificate coming within the threshold of expiring. The solution is designed to be cross tenant and requires an App Registration\SPN in the desired environment with Global Reader rights. Utilizing Azure Automation (AA) and AA resources like Variables and Credentials the runbook pulls an array of SPN’s from the environment and calculates the time until expiration before using our custom function to send the data to a Log Analytics Workspace. Finally, Azure Monitor alerts can be triggered based on a Kusto query to notify resources that there are SPN’s within the threshold for expiration.
1.2 System Details
Microsoft Azure Cloud
-	App Registrations (Service Principals)
-	Azure  Automation Account
-	Azure Log Analytics
-	Azure Monitor

1.3 Vendor
SkyCity
1.4 Version
1.0
 
2. Problem Statement
Azure services do not have a native feature to report on expiring App registrations. Without a solution in place to monitor and notify on expiration of these SPN’s solutions ranging from Custom Apps, and DevOps CI\CD Pipelines too orchestration engines like Azure Automation and Logic Apps, can and will cease to function without notice.
•	Purpose: To provide an automated mechanism of calculating and ingesting the expiration dates into Log Analytics and automatically notify resources when expiration is within threshold.
•	Requisites: This solution consists of:
o	1 Runbook consisting of the PowerShell script in this document.
o	2 Automation Variables containing the Log Analytics Workspace ID and the Log Analytics Primary Key.
o	1 SPN in the monitored cloud environment with Global Reader role.

3. Solution Design

3.1 Solution Architecture
 

4. Solution Setup Instructions
Note: These setup instructions do not describe creation of the resource components e.g. Azure Automation Account, Azure Log Analytics Workspace.  These components should be in place before following the steps below.

In the SkyCity environment the deployed resources are shown below:
Resource Type	Name
Automation Account	ss-automation-aue
Log Analytics Workspace	ss-loganalytics-monitoring
App Registration (Azure AD)	AppRegistrationMonitor
Alert Rule (Azure Monitor)	AppRegistrationsExpiring Notifications


4.1 Azure Automation Assets
4.1.1 AppRegistrationMonitor Credential
The App Registration Monitor is a SPN or App Registration that is created in the Azure Active Directory (AAD) tenant to be monitored. The SPN must have Global Reader rights in order to query all App Registrations and their property fields.
1. From the desired AAD resource navigate to App Registrations ->New Registration -> In the Name: AppRegistrationMonitor
•	Account Types: Accounts in this organizational directory only
•	Redirect URL: Blank
•	Click Register
 
2. Once the account has been created you will be redirected to the account Overview pane. Copy the value for the Application (client) ID to a notepad.
 
3. Navigate to Certificates & Secrets -> +New Client Secret
•	Description: Optional
•	Expires: 1 year
•	Click Add
•	Before navigating away Copy the Value to Notepad.
 
4. Navigate to Azure Active Directory -> Roles and Administrators -> Global Reader -> Add Assignments. Select the AppRegistrationMonitor account and click ok.

5. Navigate to the Azure Automation Account -> Credentials -> Add a Credential.
•	Name: AppRegistrationMonitor
•	Description: Optional
•	User name: Paste the Application Client ID from step 2
•	Password: Paste the Secret Value from Step 3
•	Confirm Password: Paste the Secret Value from Step 3
•	Click Create
4.1.2 LogAnalyticsPrimaryKey
The Log Analytics Primary key is an Azure Automation variable that can be encrypted to prevent unauthorized disclosure. To obtain the key, navigate to the Log Analytics Workspace -> Agents Management and copy the Primary Key field.
 
Once you have the key, return to the Azure Automation Account -> Variables -> + Add Variable.
•	Name: LogAnalyticsPrimaryKey
•	Description: Optional
•	Type: String
•	Value: Paste the key
•	Encrypted: Yes
•	Click Create
 

4.1.3 LogAnalyticsWorkspaceID
The Log Analytics Workspace ID is an Azure Automation variable that can be encrypted to prevent unauthorized disclosure. To obtain the key, navigate to the Log Analytics Workspace -> Agents Management and copy the WorkspaceID field.
 
Once you have the key, return to the Azure Automation Account -> Variables -> + Add Variable.
•	Name: LogAnalyticsWorkspaceID
•	Description: Optional
•	Type: String
•	Value: Paste the key
•	Encrypted: Optional Click Create
 

4.1.4 MonitoredTenantID
The Tenant ID for the cloud environment that is going to be monitored is an Azure Automation variable that can be encrypted to prevent unauthorized disclosure. To obtain the key, navigate to the AppRegistrationMonitor SPN in Azure Active Directory on the Overview page you will find the Directory (tenant) ID Copy the value. Once you have the ID, return to the Azure Automation Account -> Variables -> + Add Variable.
•	Name: MonitoredTenantID
•	Description: Optional
•	Type: String
•	Value: Paste the key
•	Encrypted: Optional Click Create
 

4.2 Azure Automation Account Setup
4.2.1 Import required modules
1. Go to Automation Account  Modules
2. Click Browse Galary
 
3. Browse for and import the following modules:
 

Note: if these modules have dependencies, please import the dependency first.

4.2.2 Create Runbook
1.	Go to Automation Account  Runbooks
2.	Click Create Runbook
3.	Give the runbook a title e.g. Get-AppRegistrationExpiration and set the type has PowerShell.
 

4.	Once created, copy the following PowerShell script into the provided box:
 
Note: you will need to open the attached script and copy/paste the contents.

5.	Click Save
6.	Click Publish

4.2.3 Schedule Runbook
1.	Go to Automation Account  Schedules
2.	Click Add a Schedule
3.	Create a daily schedule e.g.
  

4.2.4 Link schedule to Runbook
1.	Go to Automation Account  Runbooks
2.	Click on the Get-AppRegistrationExpiration runbook
3.	Select “Schedules”
 
4.	Click Add a Schedule and select the “Daily” schedule you created earlier.

4.3 Azure Monitor Alert
The Azure Monitor alert will run a Kusto query against the Log Analytics Workspace and find records where the expiry date = 30 days from today.

To create the Azure monitor alert rule, navigate to Monitor -> Alerts -> New alert rule.
1. Under Scope select the Log Analytics Workspace as the resource
2. For Condition select Custom Log Search, past the Kusto query below into the search query box.
AppRegistrationExpiration_CL | summarize arg_max(TimeGenerated,*) by ApplicationId_Guid_g | where DaysToExpiration_d = 30 //Change this value to the expiration threshold | where TimeGenerated > ago(1d) | project TimeGenerated, DisplayName_s, ApplicationId_Guid_g, Type_s, StartDate_value_t, EndDate_value_t, Status_s, DaysToExpiration_d
•	Input a 0 to the threshold Value box.
•	And change the evaluation to 1440 and 1440 for a daily run.
•	Click Done
 
3. Select and action group for email notification.
If you do not already have one click Create action Group and follow the prompts. Fill out the Basic and Notifications Tabs.
 
 
4. Under Customize Actions click Email Subject
•	Subject Line: WARNING:: AppRegistrations Expiring
5. Alert Rule Details:
•	Alert Rule Name: AppRegistrationsExpiring Notifications
•	Description: Optional
•	Save Alert rule to resource group: Select Log Analytics Workspace RG
•	Severity: Warning Sev 1
•	Enable alert rule upon creation: Checked
•	Suppress alert: not checked.
•	Create alert rule


5. Solutions to Known Problems/Issues

Index	Component Name  	Description
1	Symptom	
	Cause 	
	Workaround	


