* Currently, only containerised deployment is documented.
* Official builds are hosted on DockerHub under maldotcom2/ez2boot. All other sources are unoffical and unsupported.
* To run this app, you will need a container runtime such as [Docker](https://docs.docker.com/engine/install/) and Docker Compose already installed and running.
* An example minimal docker compose file is provided at deployments/compose.example, copy the contents of this to your machine in a file named compose.yaml and substitute the version for desired version. Avoid using 'latest' in production.
* The example provides minimal environment variables. For a full list of environment variables you can include in your compose file, see [Environment Variable Reference](https://github.com/maldotcom2/ez2boot/wiki/Environment-variable-reference).
* CD into this directory and run `docker compose up -d`
* The app will now be available at `http://localhost:8000` and data will be persisted in a directory named 'data' so it will not be lost if the container is replaced. If you receive a login hang on http only login, ensure SECURE_COOKIE is set to false.
* Permissions required for host: 
  * AWS IAM:
    * "ec2:DescribeInstances"    
    * "ec2:StartInstances"
    * "ec2:StopInstances"
  * Azure IAM:
    * Microsoft.Compute/virtualMachines/read
    * Microsoft.Compute/virtualMachines/start/action
    * Microsoft.Compute/virtualMachines/deallocate/action
* Add tags to servers you want to control, if using default tag key then ez2boot:{group}.
* If correctly configured, servers will shortly appear on the dashboard. Otherwise check the docker logs: `docker logs ez2boot`.