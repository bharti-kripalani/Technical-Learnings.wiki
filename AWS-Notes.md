<h2>PostgreSQL</h2>
<ul>
  <li>Compliant with SQL and allows for horizontal scaling</li>
  <li>Logical replication and technologies like containerization allow for vertical scaling</li>
  <li>Known as ORDBMS (Object Relational Database Management System) supporting various data types: JSON/JSONB, XML, Key-Value, Geometric, Geospatial, Native, UUID, Time-Series, Graph</li>
</ul>

<h3>Tools</h3>
<ul>
  <li>Crunchydata: Access DB via web browser</li>
  <li>WASM: Runs PostgreSQL in a virtual machine in a browser</li>
  <li>Downloaded DB auto-selects password and port 5432</li>
  <li>BeeKeeper Studio: Open source</li>
  <li>JackDB: Commercial</li>
  <li>JetBrains DataGrip: Commercial</li>
</ul>

<h2>Data Warehousing (OLAP)</h2>
<ul>
  <li>Redshift in AWS</li>
</ul>

<h2>Serverless Functions</h2>
<ul>
  <li>Learn difference between functions and APIs</li>
  <li>Reference: <a href="https://aws.amazon.com/about-aws/global-infrastructure/">AWS Global Infrastructure</a></li>
</ul>

<h2>Networking Concepts</h2>
<ul>
  <li>Subnet, public subnet, private subnet</li>
  <li>Encryption: AES-256, KMS</li>
  <li>ISCSI (Internet SCSI)</li>
  <li>Virtual Private Cloud (VPC)</li>
</ul>

<h2>Practical Knowledge</h2>
<ul>
  <li>Signed up for AWS console</li>
  <li>Created an IAM user</li>
</ul>

<h2>Queuing Services</h2>
<ul>
  <li>SQS</li>
</ul>

<h2>Managed Database Services</h2>
<h3>Type 1: Relational Databases (SQL)</h3>
<ul>
  <li>RDS: MySQL, SQL Server, Oracle (64TB)</li>
  <li>Aurora: Global relational DB, 99.9% availability, high scalability</li>
</ul>

<h3>Type 2: Non-Relational Databases (NoSQL)</h3>
<ul>
  <li>DynamoDB: Document database</li>
  <li>Indexes on document databases</li>
</ul>

<h3>Analytical Databases</h3>
<ul>
  <li>Data is loaded in bulk, complex queries</li>
  <li>Data flows from transactional DB (e.g., MySQL) to analytical DB (e.g., Redshift) via data pipelines</li>
  <li>Examples: Redshift, Hadoop</li>
  <li>Business intelligence: AWS QuickSight reads from analytical DB</li>
</ul>

<h2>Front-End & Storage</h2>
<ul>
  <li>EC2 instances for front-end</li>
  <li>Object storage services</li>
</ul>

<h3>Storage Services</h3>
<ul>
  <li>Elastic Block Store (EBS): Hard disk created with EC2 instance</li>
  <li>EFS: Read storage across multiple VMs</li>
  <li>Object storage: Buckets with key-value pairs (text, video, audio)</li>
  <li>REST APIs: Upload/download objects</li>
  <li>Static websites can be hosted on S3</li>
</ul>

<h3>Networking & Content Distribution</h3>
<ul>
  <li>Route53: Domain naming service</li>
  <li>CloudFront: Cache and distribute content globally</li>
</ul>

<h2>Security</h2>
<ul>
  <li>Control traffic to devices and databases using VPC</li>
  <li>Application in public subnet, database in private subnet</li>
  <li>Managed VPN for secure access</li>
</ul>

<h2>DevOps</h2>
<h3>CI/CD</h3>
<ul>
  <li>AWS Pipelines, CodeBuild, CodeDeploy: Deploy Docker images, JARs, or WAR files</li>
</ul>

<h3>Infrastructure as Code</h3>
<ul>
  <li>CloudFormation: Provision infrastructure</li>
  <li>Terraform: Script-based provisioning</li>
  <li>CDK: Provision using Java, C#, or Python</li>
</ul>

<h3>Configuration Management</h3>
<ul>
  <li>Chef</li>
  <li>Puppet</li>
</ul>

<h3>Observability</h3>
<ul>
  <li>Tracing: AWS X-Ray</li>
  <li>Logs: AWS CloudWatch Logs</li>
  <li>Metrics (e.g., CPU consumption): AWS CloudWatch</li>
</ul>