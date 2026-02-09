\# aws-ec2-rds-sqlserver-deployment



This project demonstrates deploying a production-style 2-tier cloud architecture on AWS by connecting an EC2 server to an RDS SQL Server database and accessing it securely using SQL Server Management Studio (SSMS).



The goal was to understand real-world cloud infrastructure setup, networking, and database connectivity.



---



\## 🚀 Architecture



EC2 (Application/Server)  →  RDS (Database)



\- EC2 hosts the server environment

\- RDS hosts the SQL Server database

\- Security Groups allow controlled communication between them



---



\## 🛠 Tech Stack



\- AWS EC2 (Linux)

\- AWS RDS (SQL Server)

\- Security Groups (Networking)

\- SQL Server Management Studio (SSMS)

\- Cloud Deployment



---



\## 📋 Steps Performed



\### 1. Provisioned EC2 Server

\- Launched Linux EC2 instance

\- Connected via SSH/terminal



\### 2. Created RDS SQL Server Database

\- Configured instance type, storage, and credentials

\- Obtained database endpoint



\### 3. Configured Networking \& Security

\- Set inbound/outbound security group rules

\- Opened MSSQL port (1433)

\- Allowed EC2 → RDS communication



\### 4. Established Database Connection

\- Installed SSMS

\- Connected to RDS endpoint

\- Executed SQL queries to verify connectivity



---



\## 📸 Screenshots



\### 1. RDS Database Created

!\[RDS Created](screenshots/01-rds-database-created.png)



\### 2. EC2 Instance Running

!\[EC2 Running](screenshots/02-ec2-instance-running.png)



\### 3. Editing Outbound Rules

!\[Outbound Edit](screenshots/03-editing-outbound-rules.png)



\### 4. Outbound Rules Created

!\[Outbound Created](screenshots/04-outbound-rules-created.png)



\### 5. Editing Inbound Rules

!\[Inbound Edit](screenshots/05-editing-inbound-rules.png)



\### 6. Inbound Rules Created

!\[Inbound Created](screenshots/06-inbound-rules-created.png)



\### 7. RDS Instance Running

!\[RDS Running](screenshots/07-rds-instance-running.png)



\### 8. SQL Query Execution

!\[SQL Query](screenshots/08-sql-query.png)



\### 9. EC2 Linux Terminal Access

!\[Terminal 1](screenshots/09-ec2-linux-terminal-1.jpeg)



\### 10. EC2 Linux Terminal Access (continued)

!\[Terminal 2](screenshots/10-ec2-linux-terminal-2.jpeg)



---



\## ✅ Key Learnings



\- Cloud server deployment using EC2

\- Managed database hosting with RDS

\- Networking \& security group configuration

\- Secure DB connectivity

\- Real-world 2-tier architecture design



---



\## 💡 Real-World Use Case



This setup simulates how production applications are deployed:



User → EC2 (Application Server) → RDS (Database)



Separating compute and database improves:

\- Security

\- Scalability

\- Performance

\- Reliability



---



\## 📌 Resume Description



Deployed AWS EC2 server and connected it securely with RDS (SQL Server) using configured security groups. Installed SSMS and verified end-to-end database connectivity, implementing a production-style 2-tier cloud architecture.



---



\## 👩‍💻 Author



Nikita Mehare

