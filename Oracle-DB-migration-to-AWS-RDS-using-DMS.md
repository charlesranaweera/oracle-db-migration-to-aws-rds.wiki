Welcome to the oracle-db-migration-to-aws-rds wiki!
Guide: Migrating an On-Prem Oracle Database to AWS RDS with AWS DMS
Step 1: Prepare the On-Premise Database
Ensure the Oracle database is accessible and has proper configurations.
Set up database user credentials with required permissions for migration.

Step 2: Create an RDS Instance on AWS
Log in to the AWS Management Console.
Navigate to the RDS service and choose Create Database.
Select Oracle as the database engine and configure the instance settings.
Launch the RDS instance and note down the endpoint details.

Step 3: Set Up Network Connectivity
Ensure network connectivity between the on-prem Oracle database and AWS.
Use VPN, Direct Connect, or configure public access if necessary.
Update the Security Groups of the RDS instance to allow inbound traffic from the on-premise database IP.

Step 4: Configure AWS Database Migration Service (DMS)
Go to the AWS Management Console and select DMS.
Create a Replication Instance with sufficient capacity for the migration.

Step 5: Configure Source and Target Endpoints
In DMS, create a source endpoint for the on-prem Oracle database:
Provide connection details (host, port, database name, username, and password).
Test the connection to validate the setup.
Create a target endpoint for the AWS RDS Oracle instance:
Provide the RDS endpoint details.
Test the connection to ensure it works.

Step 6: Create a Database Migration Task
In DMS, create a migration task and select the replication instance.
Choose the source and target endpoints.
Define migration type:
Full Load: Migrates all data.
Full Load and Continuous Replication: Migrates data and keeps it synchronized.
Specify table mappings if needed.

Step 7: Start the Migration
Start the migration task and monitor progress in the DMS console.
Check for errors and resolve them as needed.

Step 8: Validate the Migration
Verify data consistency between the source and target databases.
Test application connectivity with the RDS instance.

Step 9: Finalize the Migration
Cut over to the AWS RDS database.
Decommission or repurpose the on-prem Oracle database if migration is successful.

[More details check this video ](https://www.youtube.com/watch?v=7lPzc621zfA)