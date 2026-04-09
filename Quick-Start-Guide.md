### Intro
Currently, only containerised deployment is documented.
Official builds are hosted on DockerHub under maldotcom2/ez2boot. All other sources are unoffical and unsupported.

### Prerequisites
* To run this app, you will need a container runtime such as [Docker](https://docs.docker.com/engine/install/) and Docker Compose already installed and running.
The docker host requires implicit access to cloud credentials. For best results, use a docker host in your cloud environment which is assigned IAM permissions. For example, if running on Docker installed on an ec2 instance, the instance should have an IAM role with the required permissions attached.
* Permissions required for host: 
  * AWS IAM:
    * "ec2:DescribeInstances"    
    * "ec2:StartInstances"
    * "ec2:StopInstances"
  * Azure IAM:
    * Microsoft.Compute/virtualMachines/read
    * Microsoft.Compute/virtualMachines/start/action
    * Microsoft.Compute/virtualMachines/deallocate/action

### Setup
* An example minimal docker compose file is provided in this repo at deployments/compose.example, copy the contents of this to your docker host machine in a file named compose.yaml and substitute the version for desired version. Avoid using 'latest' in production.
* The example provides minimal environment variables for AWS. 
* For Azure, swap the AWS_REGION variable for AZURE_SUBSCRIPTION_ID and set the cloud provider to "azure". 
* For a full list of environment variables you can use to customise your ez2boot deployment, see [Environment Variable Reference](https://github.com/maldotcom2/ez2boot/wiki/Environment-variable-reference).
* CD into the directory of compose.yaml and run `docker compose up -d`

### Operation
* The app will now be available at `http://localhost:8000` and data will be persisted in a directory named "data" so it will not be lost if the container is replaced. If you receive a login hang on http login, ensure SECURE_COOKIE is set to false. 
* You'll be prompted to create a user account. After account creation and initial login, you should land on the dashboard, where no servers will be visible.
* In your cloud console, tag the servers you want to control with ez2boot. By default, the tag key is "ez2boot" and the tag value is a group name of your choosing.
* If correctly configured, servers will shortly appear on the dashboard. By default, this will occur in less than 1 minute. Otherwise check the docker logs for errors: `docker logs ez2boot`.
* Test the functionality by turning off the server via the console, and then use ez2boot to create a session. Ensure the server boots and is displayed as online on the dashboard.