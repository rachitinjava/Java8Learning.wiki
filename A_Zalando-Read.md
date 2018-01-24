Iaas Gartner's Magic Quadrant leader for 6th consecutive year.

Niche - Challengers - Leaders - Visionaries

What is a region? what is an AZ?

A region is a geographical area/physical location and each region is consists of 2 or more availibility zone AZ.
AZ is a data center.


What is an Edge Location?
Edge location are the endpoints of AWS which is used for caching the content.typically consists of CloudFront/Amazon's
CDN.

AWS Services :

1) EC2 (Elastic Compute Cloud) : Virtual Machines

2) EC2 Container Services : Like Docker

3) Elastic Beanstalk

4) Lambda

5) Lightsail - Virtual Private Service - Fixed IP for RDP/SSH

6) Batch - Batch Computing  

Storage

1) S3 (Simple Storage Service) : Object based storage. It has buckets. You Upload files into buckets.

2) EFS (Elastic File System) : Network attached storage.

3) Glacier - Data Archival - Cheap

4) Snowball - Large amount of data into data center.

5) Storage Gateway - Virtual machine/Applicances that replicate info to S3.

Databases :

1) RDS (Relational Database Service) : MySql, MSSQL, Aurora (MySQL) , Posegres

2) DynamoDB ( Non-relational db)

3) ElasticCache : It is the way of caching commonly queried things from your database server. Free us the db

4) RedShift : Datawarehousing / Business Intelligence...Complex queires..management want to know the gain and loss

Migration :

1) Hub : Tracking service ..as you migrate to AWS

2) Application Discovery Service : tracking dependecy for your app.

3) Database Migration Service : IT is very easy for you to migrate your database from on-premise to AWS.

4) Server Migration Service:

5) Snowball : migrating large amount of data to aws cloud

Networking and Content Delivery : 

1) VPC (Virtual Private Cloud) : Virtual datacentres...configure firewall and other stuff..very important

2) Cloud Front : Amazon's CDN...store closure to your edge location...

3) Route53 : DNS service... -> IPv4 / Ipv6

4) API Gateway: way of creating APIs for other services to talk to

5) Direct Connect : Dedicated line from your office.. important

Developer Tools :

1) CodeStar : Project managing your code..Continous delivery

2) Code Commit : Private git...like repository

3) Code Build : Compile Code

4) Code Deploy : Code deployment..

5) Code Pipleline : Automate the steps to release the software..

6) X-Ray..

7) Cloud 9 : IDE environment

Part - 3:

Management Tools : 

1) Cloud Watch : Monitoring Service..SysOP

2) Cloud Formation : Solution Architect...way of scripting infrastructure..template and then i can deploy anything

3) Cloud Trail : Log changes to AWS environment and it is turned on default. very important

4) Config : Monitors the configuration.

5) OpsWorks : Automating your environments...

6) Service Catalog : Catalog of IT services...

7) System's manager : Patch management..

8) Trusted Advisor : Advice across mutiple discipline..advice on AWS/port open/save money on AWS..

9) Managed Services : AWS can do  it for you..you don't have to worrry about EC2s

Media Services : 

1) Elastic Transcoder : Video -> Resizes..

2) Media COnvert - content for bradcast

3) Media Live - HQ video streams to deliver to bradcast

4) Media Package - Protect

5) Media Store - Storage to optimize the media  

6) Media Tailor - 

Machine Learning : 

1) SageMaker : DeepLearning coding for their environment.Neural Nw

2) Comprehend : Sentiment Analysis for data

3) DeepLens : Artifically Aware Camera...physical hardware

4) Lex : Amazon alexa services.. AI way of chatting to customers..

5) Machine Learning :  DataSet and then analyze it..predict based on that..recommended products

6) Polly : Text -> Speech and also accent..

7) ReKognition : upload the file -> then it tell what is on the file... like wise it is a video..

8) Amazon translate : it is just like google translate..

9) Trancribe : Automatic Speech Recognigiton.. Speech -> Text

Analytics : 

1) Athena : It allows you to run SQL queries against S3 bucket...sql to objects in your bucket...

2) EMR (Elastic Matriges ): Big data solutions..analysis.. important

3) Cloud Search : 

4) Elastic Search Services

5) Kinesis : way of ingesting large amount of data .. important

6) Kinesis Video Stream : ingest large amount of video

7) QuickSight : BI tool...

8) Data Pipeline: Way of moving data between different AWS.. important

9) Glue : ETL (Extract/Transform/Load)

Security & Identity & Compliance :

1) IAM : 

2) Cognito : Device Authentication

3) GuardDuty : To know malicious service

4) Inspector :  TO run test..Security vulnerability..

5) Macie : Scan S3 buckets..like PII

6) Certificate Manager : SSL certificate for free

7) CloudHSM - Hardware Security Module : used them to store your keys...

8) Directory Services : Integrating Microsoft ADs with these services...

9) Web App FireWall (WAF) : XSS, SQL injection  

10) Shield : detoast attacks

11) Artifact : AWS compliant reports..PCI reports...

MOBILE sERVICES;

1) Mobile Hub : Mobile app to AWS backend

2) Pinpoint  : push notifications...

3) AWS AppSync : 

4) Device Farm : Testing your apps on real life devices..

5) Mobile Analytics :

AR/VR (Augment Realty/Virtual Realty):

Sumerian..

Application Integration :

1) Step Functions:

2) Amazon MQ : Messsage Queues

3) SNS : Notification Servies

4) SQS : Decoupling the infrastructure..

5) SWF : Simple workflow service...

Customer Engagement:

1) Connect : Customer ENgagement

2) Simple Email Service : large amount of emails

Business Productivity

1) Alexa for business : Dial into a meeting room...reorder ink for a printer..not that imp

2) Chime : Video conferencing

3) Work Docs : it's like a dropbox

4) WorkMail : it is like Office 365..

Desktop and appstreaming

1) WorkSpaces : VDI solutions

2) Appstream 2.0 : Way of streaming the actual application..like citrix 

IoT 

1) iOT

2) iOT Device Management

3) Amazon FreeRTOS

4) GreenGRass : 

GameDevelopers:

1) GameLift

