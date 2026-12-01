 # Splunk – Log Analysis & Security Monitoring Lab
 
Developed a foundational understanding of how security analysts use Splunk to search log data, investigate account activity, identify potentially suspicious behavior, and support security monitoring and incident investigations.

## Project Overview

This hands-on lab explored the fundamentals of Splunk, focusing on data ingestion, indexing, searching, and analyzing system logs for security monitoring and investigation.

- Explored how to add data into Splunk from different sources.
- Learned how indexes organize collected log data and how to search across all accessible indexes.
- Examined fields to identify important information within log events, such as usernames, IP addresses, timestamps, and activity types.
- Explored authentication logs to identify account login activity and investigate successful and failed login attempts.
- Reviewed system and PowerShell logs to understand how Splunk can help identify commands executed on a system.
- Practiced using Search Processing Language (SPL) to retrieve and filter log data.
- Security Event Investigation

1. Add Data
- Allows you to bring data into Splunk.
- Data can come from log files, servers, applications, network devices, and other sources.
- Splunk indexes the data so you can search and investigate it.

<img width="1350" height="423" alt="image" src="https://github.com/user-attachments/assets/803010ee-a0c2-4b31-956e-5e7c9915c77c" />

Then click Monitor and then it'll take you to this page click Local Event Logs. Here you edit what is available for viewing. 

<img width="1746" height="688" alt="image" src="https://github.com/user-attachments/assets/180f3fa5-c192-4d59-a975-4729fd6915d1" />

  
2. Search Index
- An index is where Splunk stores and organizes incoming data.
- Searching index=* allows you to search across all indexes you have permission to access.
- Searching a specific index limits your results to that index.
Example:
index=*

<img width="907" height="321" alt="image" src="https://github.com/user-attachments/assets/282b854a-5017-4d12-bb83-a794623b6d83" />



3. Fields
Think of fields like chapters or labels in a book. They help organize information so you can find specific details within a log.

Examples:
- user – Who performed an action?
- src_ip – What IP address did the activity come from?
- action – What action occurred?
- host – Which device generated the event?

  <img width="1461" height="618" alt="image" src="https://github.com/user-attachments/assets/4aae2e5a-e289-4717-b60e-9242d498e4a8" />

4. Login Activity
To investigate who logged into an account, you can search authentication logs.

<img width="975" height="901" alt="image" src="https://github.com/user-attachments/assets/daf24cc7-c891-4697-ad61-4a08765ca9ab" />

Example:
index=* "login"


You can look for:
- Username
- Login time
- Source IP address
- Successful logins
- Failed login attempts




  <img width="975" height="532" alt="image" src="https://github.com/user-attachments/assets/91eb2af1-0766-430d-bd9a-98d0a68e133c" />

5. Commands and Code Activity
Splunk can help you investigate commands executed on a system.

For example, PowerShell logs may show what commands were executed and when.

Example:
index=* powershell


You can investigate:
- Commands executed
- User accounts associated with activity
- Timestamps
- Systems where commands were executed
Note: The exact information available depends on which logs and data sources have been configured.



## What I learned ## 

## **What I Learned**

I learned how to navigate Splunk, search log data, and use filters to find specific information. I practiced reviewing login activity, identifying usernames and IP addresses, and using PowerShell logs to see what commands were executed on a system. This lab helped me better understand how security analysts use Splunk to monitor activity, investigate suspicious behavior, and identify potential security threats.
