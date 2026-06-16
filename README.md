# Internship Project Documentation 
## Project 1  
Title: Disaster Recovery Architecture with Cross-Region Replication and Automated 
Failover. 

## Introduction: 
Disaster Recovery (DR) is a critical aspect of cloud computing that ensures business 
continuity in case of system failures such as region outages, hardware issues, or 
network failures. 
In healthcare systems, maintaining data availability and integrity is very important. 
Any downtime can lead to serious consequences. Therefore, a robust DR strategy is 
required. 
This project focuses on designing a Disaster Recovery architecture using AWS 
services to ensure high availability and minimal downtime.
## Key Concepts: 
High Availability: System remains accessible at all times 
Fault Tolerance: System continues to work even after failure 
RTO (Recovery Time Objective): Time required to restore the system 
RPO (Recovery Point Objective): Maximum acceptable data loss
## Architecture Overview: 
This architecture uses a Primary Region and a Secondary (Disaster Recovery) 
Region. 

Components Used: 

EC2 – Application server

RDS – Database

S3 – Storage

IAM – Access management
## Architecture Diagram:
![](/Images/Screenshot%20(704).png)

## Working: 
1) Application runs on EC2 in primary region 
2) Data stored in RDS and S3 
3) S3 replication enabled to DR region 
4) RDS Read Replica created in DR region 
5) In case of failure, traffic is redirected to DR region

## Implementation Steps: 
1) Primary Infrastructure Setup: 

- Launched EC2 instance in Mumbai region 
- Installed Nginx web server 
- Deployed Application

![](/Images/Screenshot%20(640).png)
![](/Images/Screenshot%20(641).png)

2) Database Setup (RDS): 
- Created MySQL RDS instance 
- Connected EC2 to database 
- Created database and table

![](/Images/Screenshot%20(642).png)

![](/Images/Screenshot%20(644).png)

![](/Images/Screenshot%20(643).png)

![](/Images/Screenshot%20(649).png)

3) Create Read Replica 
- RDS → Create Read Replica 
- Region: Singapore

![](/Images/Screenshot%20(658).png)

4) DR EC2 Setup 
- Launch EC2 in Singapore

![](/Images/Screenshot%20(651).png)

5) S3 Bucket 
- Create in Mumbai 
- Upload files

![](/Images/Screenshot%20(653).png)

![](/Images/Screenshot%20(656).png)

6) S3 Replication 
- Create IAM role 
- Enable replication (Mumbai → Singapore)

![](/Images/Screenshot%20(654).png)

![](/Images/Screenshot%20(661).png)

7) Failover Testing (Manual) 
Steps: 
- Stop primary database 
- Promote read replica

![](/Images/Screenshot%20(660).png)

![](/Images/Screenshot%20(662).png)

![](/Images/Screenshot%20(663).png)

8) Result 
System recovered using DR region 
- RTO: ~5–10 min 
- RPO: Near zero
## Lessons Learned 
During the development of this project, the following concepts were learned: 
- Multi-region cloud architecture design 
- Disaster recovery planning 
- RDS Read Replica configuration 
- Cross-region data replication 
- Failover strategy implementation 
- Understanding RTO and RPO 
## Conclusion 
This project demonstrates how AWS services can be used to implement a reliable 
Multi-Region Disaster Recovery architecture. 
By using amazon RDS Read Replica and Amazon S3 Cross-Region Replication, the 
system ensure that application data and services remain available even during 
regional failures.
Project 2  
Title: Containerized Multi-Service Application with Service Mesh and Internal 
Traffic Control 

---

## Project 2  
Title: Containerized Multi-Service Application with Service Mesh and Internal 
Traffic Control 
## Introduction: 
In modern software development, applications are designed using microservices 
architecture instead of traditional monolithic architecture. This approach divides 
applications into smaller, independent services that can be developed, deployed, and 
scaled individually. 
This project demonstrates the deployment of a multi-service application using 
Docker for containerization and Kubernetes for orchestration. 
The application consists of multiple services that communicate internally within a 
Kubernetes cluster. 
## Objectives: 
- To develop a microservices-based application 
- To containerize applications using Docker 
- To deploy applications on Kubernetes cluster 
- To enable communication between services 
- To access the application using Kubernetes networking 
- Architecture Overview: 
1) Architecture Description 
The system consists of: 
- Local Kubernetes cluster using Minikube 
- Three microservices (User, Order, Payment) 
- Docker images stored in Docker Hub 
2) Flow of Execution: 
- User sends request 
- Request reaches Kubernetes Service 
- Service forwards request to Pods 
- Pods run the application containers 
- Response is returned to user

## Architecture Diagram:

![](/Images/Screenshot%20(705).png)

## Working: 
1) Each microservice is developed using Flask 
2) Docker is used to containerize each service 
3) Docker images are pushed to Docker Hub 
4) Kubernetes Deployments create pods for each service 
5) Kubernetes Services expose the pods 
6) Application is accessed using port forwarding 
- Tools & Technologies Used  
• Docker  
• Kubernetes  
• Kubectl  
• EC2 / Minikube 
## Implementation Steps: 
1) EC2 Instance Setup: 
 
- Steps performed:  
1. Launch EC2 instance 
2. Configure security group

![](/Images/Screenshot%20(686).png)

2) Install Docker, Kubectl, Minikube0

![](/Images/Screenshot%20(683).png)

3) Start Minikube Cluster

![](/Images/Screenshot%20(685).png)

4) Create Microservices 
- Create 3 services using Flask  
- Each runs on port 5000 
mkdir microservices-project 
cd microservices-project 
mkdir user-service order-service payment-service 
cd user-service nano app.py 

![](/Images/Screenshot%20(708).png)

5) Dokerization 
- Create Dockerfile 
- Build and push images to DockerHub

![](/Images/Screenshot%20(709).png)

![](/Images/Screenshot%20(687).png)

Images on Dockerhub 

![](/Images/Screenshot%20(699).png)
6) Kubernetes Deployment 
- Create deployment YAML files 
- Deploy services with replicas 
kubectl apply -f user-deployment.yaml 
kubectl apply -f order-deployment.yaml 
kubectl apply -f payment-deployment.yaml 
kubectl get pods 
7) Kubernetes YAML Configuration 
user-deployment.yaml 

apiVersion: apps/v1 

kind: Deployment 

metadata: 

name: user-service 

spec: 

replicas: 2 

selector: 

matchLabels: 

app: user 

template:

metadata:

labels: 

app: user

spec: 

containers: - name: user-container 

image: mayuriinavale/user-service:v1 

ports: - containerPort: 5000 

Similar YAML configurations were created for Order Service and Payment Service with appropriate changes in names and images.

8) Verify Pods 

![](/Images/Screenshot%20(688).png)

9) Access Application 
The application was accessed using kubectl port-forward, and the service was tested 
in another terminal using curl command. The User Service responded successfully. 
1. Access Application using Port Forward :  
Command : kubectl port-forward svc/user-service 5000:5000

![](/Images/Screenshot%20(694).png)

2. Test Application on browser using localhost The application was tested using 
localhost command and responded successfully.  
Commnad : localhost:5000 
Traffic Control Logic 
- Traffic flows sequentially between microservices:  
- User → User Service → Order Service → Payment Service  
- Kubernetes automatically load balances traffic between multiple pods 
(replicas) 

![](/Images/Screenshot%20(689)user.png)

![](/Images/Screenshot%20(691)order.png)

![](/Images/Screenshot%20(693)pay.png)

## Conclusion 
This project demonstrates a containerized multi-service application using Docker 
and Kubernetes. Three microservices (User, Order, Payment) were deployed 
successfully. Kubernetes deployments and services enabled smooth communication. 
Traffic routing and load balancing were handled efficiently. Overall, it provided 
hands-on experience with microservices and Kubernetes. 

--- 
## Project 3 
Title: Secure CI/CD Pipeline with Role-Based Access and Environment Promotion 
Strategy 
## Introduction: 
This project focuses on building a secure CI/CD pipeline using Jenkins that 
enforces structured deployment practices and strict access control. The pipeline 
follows a multi-stage deployment approach, promoting applications from 
Development to Staging and finally to Production. 
This project implements a secure CI/CD pipeline using Jenkins, focusing on: 
- Controlled access to production environments  
- Structured deployment flow across multiple stages  
- Secure approval mechanisms before production release  
The solution ensures that only authorized users can deploy to production while 
maintaining a smooth and automated deployment process. 
## Objective: 
The main objectives of this project are: 
- To design a secure CI/CD pipeline  
- To implement Role-Based Access Control (RBAC)  
- To establish environment promotion (Dev → Staging → Production)  
- To introduce a manual approval mechanism before production deployment  
- To ensure environment isolation using Amazon Web Services EC2 instances 
## Architecture Overview: 
The architecture is designed to automate the software delivery process while 
enforcing strict security controls. 
 
Key Components: 
- Source Code Management 

  Code is stored and managed in GitHub  
- CI/CD Pipeline Tool 

  Jenkins is used to automate build, test, and deployment stages  
- Compute Infrastructure 
   
   Three separate EC2 instances are used for:  
o Development (Dev)  
o Staging  
o Production  
- Access Control  
o Developers: Limited access (no production deployment)  
o Admins: Approval authority for production  
- Approval Gate

    Manual approval step ensures controlled release to production 

    ##  Architecture Diagram:

    ![](/Images/Screenshot%20(710).png)

## Working: 
1) Developer pushes code to GitHub  
2) Jenkins pipeline is triggered  
3) Application is built and tested  
4) Deployed to Dev environment  
5) Promoted to Staging  
6) Admin approves deployment  
7) Application is deployed to Production 
## Tools & Technologies 
- Jenkins 
- GitHub  
- AWS EC2  
- IAM 
## Implementation Steps: 
1) Environment Setup (EC2 Instances) 
- Created 3 EC2 instances: 
• Dev Server  
• Staging Server  
• Production Server 

- Instance type: t2.micro  
• Installed: 
• Dev: Java + Jenkins 

• Staging & Production: Git

![](/Images/Screenshot%20(630).png)

- Installed Jenkins in dev server

![](/Images/Screenshot%20(713).png)

- Installed git in staging server 

![](/Images/Screenshot%20(714).png)

- Installed git and nginx on production server 

![](/Images/Screenshot%20(715).png)

2) Application Setup (GitHub) 
- Created GitHub repository 
- Added sample index.html file  
- Clone this repository on production server

![](/Images/Screenshot%20(632).png)

3) Jenkins Setup (Dev Server) 
- Installed Java 17 and Jenkins 
- Started and enabled Jenkins service  
- Accessed Jenkins via browser using public IP 
- Installed required plugins:  
o  Pipeline  
o  Git 
o  SSH Agent  
o  Role-Based Authorization Strategy



![](/Images/Screenshot%20(717).png)

4) Role-Based Access Control (RBAC)  
- Enabled Role-Based Authorization in Jenkins

![](/Images/Screenshot%20(627).png)

5) Creating a New Pipeline Job in Jenkins

![](/Images/Screenshot%20(624).png)

- Jenkins Pipeline Code 

pipeline 
{
  
  agent any 
 
    stages { 
 
        stage('Build') { 
            steps { 
                echo "Building application..." 
            } 
        } 
 
        stage('Unit Test') { 
            steps { 
                echo "Running tests..." 
            } 
        } 
 
        stage('Deploy to Dev') { 
            steps { 
                echo "Deploying to Dev..." 
            } 
        } 
 
        stage('Deploy to Staging') { 
            steps { 
                echo "Deploying to Staging..." 
            } 
        } 
 
        stage('Approval') { 
            steps { 
                input message: "Approve deployment to Production?", ok: "Approve" 
            } 
        } 
        stage('Deploy to Production') { 
            steps { 
                sshagent(['prod-server-key']) { 
                    sh ''' 
                    ssh -o StrictHostKeyChecking=no ubuntu@51.20.136.236 " 
                    cd /var/www/secure_ci_cd_app && 
                    git pull origin master 
                    
                    " 
                    ''' 
                } 
            } 
        } 
 
    } 
       } 

![](/Images/Screenshot%20(626).png)

6) Adding SSH Credentials for Production Server in Jenkins 
SSH key (prod-server-key) added in Jenkins credentials for secure connection with 
the production EC2 server.Used in the pipeline through SSH Agent to perform 
deployment operations.

![](/Images/Screenshot%20(639).png)

7) Pipeline Build Execution

![](/Images/Screenshot%20(621).png)

• Manual Approval Stage in Jenkins Pipeline 

![](/Images/Screenshot%20(622).png)
• Successful Pipeline Execution (Production Deployment)

![](/Images/Screenshot%20(623).png)

8) Creating Developer User in Jenkins 
- Developer user created in Jenkins with limited access permissions.Used to test 
role-based access control in the pipeline

![](/Images/Screenshot%20(637).png)

• Creating Role in Jenkins using Manage Roles 
A developer role is created in Jenkins using the Manage Roles section. Specific 
permissions are defined to control user access.

![](/Images/Screenshot%20(638).png)

• Assigning Role to Developer User 
The developer role is assigned to the user.This ensures the user gets limited access 
based on defined permissions

![](/Images/Screenshot%20(718).png)

9) Pipeline Execution by Developer User (Approval Restricted) 
The pipeline was successfully triggered and executed by the developer 
user.However, the user was not allowed to approve the production deployment.The 
approval option is restricted due to Role-Based Access Control (RBAC). 

![](/Images/Screenshot%20(634).png)

- This ensures that only authorized users (Admin) can approve production 
deployment 

![](/Images/Screenshot%20(636).png)

10) CI/CD Pipeline Workflow 
1. Developer pushes code to GitHub 
2. Jenkins triggers pipeline  
3. Build process starts  
4. Unit testing is performed  
5. Application is deployed to Dev environment 
6. Then deployed to Staging  
7. Manual approval is required  
8. After approval, deployed to Production

11) Security Features 
- Role-Based Access Control (RBAC)  
- Restricted production deployment  
- Manual approval gate  
- Environment isolation (separate EC2 servers) 

##  Conclusion  
This project builds a secure CI/CD pipeline with proper access control and stage
wise deployment (Dev → Staging → Production). It prevents unauthorized 
production deployments using role-based access and a manual approval step, 
ensuring safer and more reliable releases.

--- 

## Project 4 
Title: Cost Optimization and Resource Governance using AWS Budgets and 
Automated Cleanup 
##  Introduction 
In cloud environments, unmanaged resources such as unused EC2 instances, 
unattached EBS volumes, and idle Elastic IPs can lead to unnecessary costs. This 
project focuses on implementing a cost optimization and governance solution using 
AWS services. 
By leveraging AWS Budgets, AWS Lambda, and CloudWatch, this system 
continuously monitors resource usage, sends alerts when thresholds are exceeded, 
and automatically cleans up unused resources to reduce expenses. 
## Objective  
- Monitor AWS cost usage  
- Set budget alerts 
- Identify unused resources  
- Automatically clean up unused resources  
- Reduce overall cloud cost 
### Key Concepts 
- Cost Optimization: Reducing unnecessary cloud spending 
- Resource Governance: Managing and controlling cloud resources efficiently 
- AWS Budgets: Tracks spending and sends alerts 
- AWS Lambda: Automates cleanup tasks 
- CloudWatch: Logs and monitors activities 
- Idle Resources: 

    - Stopped EC2 instances 

    - Unattached EBS volumes

    - Unused Elastic IPs

 ##  Architecture Overwiew 
1. AWS Budgets 
-  Tracks monthly cost usage 
- Sends alerts at thresholds (80%, 100%) 
2. CloudWatch 
- Triggers events or schedules Lambda execution 
- Stores logs of cleanup actions 
3. AWS Lambda 
- Detects unused resources 
- Stops or deletes them based on conditions 
4. AWS Resources 
- EC2 instances 
- EBS volumes 
- Elastic IPs   

## Architecture Diagram 

![](/Images/Screenshot%20(720).png)

## Working 
1. AWS Budgets monitors monthly spending 
2. When usage crosses threshold: 
- Alert is sent via SNS (optional) 
3. CloudWatch triggers Lambda on schedule (e.g., daily) 
4. Lambda function: 
- Finds unused resources 
- Stops EC2 instances 
- Deletes unattached EBS volumes 
- Releases unused Elastic IPs 
5. All actions are logged in CloudWatch 
6. Reports can be generated for tracking savings 
## Technologies Used 
-  AWS Budgets  
-   AWS Lambda 
-   Amazon EC2  
-   Amazon EBS 
-   CloudWatch 
- Implementation Steps 
1) Budget Setup 
1) Created AWS Budget with a limit of 1000 units.

   AWS Budget created with a limit of 1000 units to monitor cloud spending. 
2) Set threshold alerts:  
Two alert thresholds are configured at 80% and 100% to notify when usage 
approaches or exceeds the budget.  
   - 80% alert  
   - 100% alert

![](/Images/Screenshot%20(606).png)

![](/Images/Screenshot%20(607).png)

2) IAM Role Creation for Lambda 
1. Created an IAM role for Lambda function.  
2. Attached required permissions: 
    - AmazonEC2FullAccess 
    - CloudWatchLogsFullAccess  
3. This role allows Lambda to access EC2 resources and write logs to CloudWatch.

![](/Images/Screenshot%20(609).png)

3) Lambda Function Creation  
- Created a Lambda function for automation.  
- Logic:   
   • Detect unused resources  
   • Stop or delete after specific time  
- Used IAM role for permissions

![](/Images/Screenshot%20(601).png)

4) EventBridge Trigger Setup 
Configured EventBridge rule to trigger Lambda automatically on a schedule 
(daily/hourly). 
- Ensures continuous monitoring and cleanup.

![](/Images/Screenshot%20(610).png)

5) EC2 Cleanup Automation 

1) Stopping EC2 Instance  

     EC2 instance is stopped to simulate an unused resource. 
2) Lambda Code for EC2 Cleanup 

     Lambda function code written to detect and manage unused EC2 instances.  
3) Lambda Function Deployment and Testing 

    Lambda function deployed and tested successfully for EC2 cleanup

![](/Images/Screenshot%20(602).png)

4) EC2 Instance Terminated  
Unused EC2 instance terminated successfully using Lambda automation.

![](/Images/Screenshot%20(604).png)

5) Logging and Reporting 
- When EC2 instances are terminated, the Lambda function records all actions 
in CloudWatch Logs. 
- It includes details like instance ID, termination status, and execution result. 
- This helps in tracking which instances were deleted, verifying automation, and 
analyzing cost savings.

![](/Images/Screenshot%20(603).png)

6) EBS and Elastic IP Cleanup 

1. EBS Volume Cleanup 
- Elastic IPs that are not associated with any running EC2 instance continue to 
incur charges. 
- The Lambda function detects such unused Elastic IPs and releases them 
automatically. 
- This helps in optimizing network resource usage and minimizing avoidable 
costs.

![](/Images/Screenshot%20(612).png)

![](/Images/Screenshot%20(613).png)

![](/Images/Screenshot%20(611).png)

• Unused EBS volumes deleted successfully.

![](/Images/Screenshot%20(615).png)

![](/Images/Screenshot%20(616).png)

2) Elastic IP Cleanup 
- Elastic IPs that are not associated with any running EC2 instance continue to 
incur charges. 
- The Lambda function detects such unused Elastic IPs and releases them 
automatically. 
- This helps in optimizing network resource usage and minimizing avoidable 
costs.

![](/Images/Screenshot%20(617).png)

![](/Images/Screenshot%20(618).png)

• Unused Elastic IP released to reduce cost. 

![](/Images/Screenshot%20(620).png)

7) Key Features 
- Automated cost optimization 
- AWS Budget alerts for cost control 
- Lambda-based serverless cleanup 
- Scheduled execution using EventBridge 
- EC2, EBS, and Elastic IP cleanup 
- CloudWatch logging for monitoring 
- Improved resource governance 
- Fully automated and scalable solution 
##   Conclusion 
This project automates cost optimization by identifying and cleaning unused 
AWS resources. 
It reduces cloud expenses, improves resource utilization, and ensures efficient 
governance. 
With automated monitoring, scheduling, and logging, the system provides a reliable 
and scalable solution for cloud management.

--- 

## Project5 
Title: End-to-End Observability Stack with Metrics, Logs, and Tracing in 
Kubernetes 
## Introduction 
In modern cloud-native environments, applications are deployed as 
microservices on Kubernetes, making monitoring and debugging complex. 
Traditional monitoring is not sufficient to understand system behavior. This project 
implements a simplified observability solution using Prometheus, Grafana, and 
Kubernetes native logging, providing essential visibility into system performance 
and application behavior. 
## Objective 
- Monitor Kubernetes cluster and applications  
- Collect metrics using Prometheus 
- Visualize data using Grafana dashboards  
- Track CPU, memory, and pod performance  
- Improve system visibility and reliability 
### Key concepts 
- Observability 
Understanding system health using metrics and logs 
- Metrics 
- CPU usage  
- Memory usage  
- Pod performance 
- Logs 
- Output generated by containers  
- Accessed using kubectl logs 
- Architecture overview 
1. Metrics Layer 
- Prometheus collects metrics from Kubernetes cluster  
- Grafana visualizes metrics using dashboards 
2. Logging Layer  
- Logs are stored within Kubernetes  
- Accessed using kubectl logs command 
- Flow 
- Kubernetes → Prometheus → Grafana  
- Kubernetes → kubectl logs → User  
## Architecture Diagram

![](/Images/Screenshot%20(723).png)

## Tools & Technologies  
- Kubernetes Cluster 
- Prometheus (Metrics Collection)  
- Grafana (Visualization) 
## Implementation Steps 
1) EC2 Instance Setup 
An EC2 instance was launched and configured for the project setup. 
Required security group rules were added to allow access for SSH and 
monitoring purposes.

![](/Images/Screenshot%20(664).png)

2) Kubernetes Cluster Setup  
Minikube was installed to create a local Kubernetes cluster. 
The cluster was verified using the command: 
kubectl get nodes 

![](/Images/Screenshot%20(669).png)

3) Helm Installation 
Helm was installed using the official installation script. The installation was verified 
by checking the Helm version, confirming it is ready for use. 

![](/Images/Screenshot%20(670).png)

4) Install Prometheus and Grafana 
- Prometheus and Grafana were installed using Helm charts from the Prometheus 
community repository. 
These tools are used for collecting and visualizing system metrics. 
- Pod and services


![](/Images/Screenshot%20(671).png)

![](/Images/Screenshot%20(672).png)

6) Port Forward Setup 
Port forwarding was configured to access Grafana locally from the browser. 
This allows visualization without exposing services externally. 

![](/Images/Screenshot%20(674).png)

7) Access Grafana 
Grafana was accessed through the browser using the forwarded port. 
Login credentials were used to open the dashboard interface.

![](/Images/Screenshot%20(673).png)

8) Grafana Dashboard Setup  
Grafana dashboards were configured and connected to Prometheus as a data source. 
System metrics such as CPU usage, memory usage, and node performance were 
visualized.

![](/Images/Screenshot%20(676).png)

![](/Images/Screenshot%20(681).png)

## Conclusion 
This project successfully implemented a lightweight observability setup in 
Kubernetes using Prometheus and Grafana. 
System metrics like CPU, memory, and network usage were effectively visualized 
through dashboards. 
The setup improves system visibility and helps in performance monitoring and 
basic troubleshooting.


















