### Overview for Part 2

In **Part 2** of the project, you are required to create and deploy a Docker container on an Amazon EC2 instance, demonstrating your ability to work with cloud infrastructure and containerization. This involves setting up an EC2 instance, configuring it with necessary software, deploying static content using Nginx, and documenting the process.

Key steps include:

1. **Create an EC2 Instance**: 
   - Launch an EC2 instance using a free-tier Ubuntu AMI. Ensure security configurations are in place, especially for SSH access.

2. **Install Docker**: 
   - Install Docker on your EC2 instance to run containers. Verify Docker is installed and running properly.

3. **Create a Docker Container**: 
   - Set up a Docker container that serves a static website using Nginx. The container should include HTML, CSS, JavaScript, and Bootstrap for styling and interaction.

4. **Deploy the Website**: 
   - Deploy your Docker container to serve the static website on the EC2 instance. Verify deployment by accessing the website using the EC2 instance’s public IP.

5. **Document the Process**: 
   - Use GitHub to track and document your work. A GitHub Wiki is required for step-by-step documentation, and you will need to upload a YouTube video showing your Docker setup, container creation, and website deployment.

6. **Address Special Issues**: 
   - Investigate what happens when an EC2 instance is stopped, such as potential data loss and how to save the instance state using Amazon Machine Images (AMIs).
   - Explore the impact of rebooting an EC2 instance, particularly the change in IP addresses, and learn how to maintain a static IP using Elastic IPs. Also, analyze the costs and implications of these actions.

This part of the project demonstrates your understanding of deploying scalable applications in the cloud using Docker and AWS, as well as your ability to troubleshoot and solve common challenges related to cloud instances and static content hosting.

### Technologies Used in Part 2

1. **Amazon Web Services (AWS)**:
   - **Amazon EC2**: A scalable virtual server in the cloud, used to deploy and run the Docker container.
   - **Amazon S3 (Simple Storage Service)**: Used to store backups of the EC2 instance (as an AMI) to prevent data loss when the instance is stopped.
   - **Elastic IP**: To maintain a static IP address when the EC2 instance is rebooted.

2. **Docker**:
   - **Docker Container**: A lightweight, standalone package that includes everything needed to run the static website (Nginx, HTML, CSS, JS).
   - **Dockerfile**: Defines the environment setup for the Docker container, including Nginx and static content configurations.

3. **Nginx**:
   - Used as a web server within the Docker container to serve static content (HTML, CSS, JS) to users through the EC2 instance.

4. **GitHub**:
   - **GitHub Repository**: Stores the source code (HTML, CSS, JS) and Docker configuration files.
   - **GitHub Wiki**: Used to document the steps for setting up the Docker container, deploying it to EC2, and solving special issues.
   - **GitHub Pages**: Manages the project and version control system.

5. **Bootstrap**:
   - Frontend framework for designing responsive websites, providing pre-designed components like navigation bars, buttons, and forms.
   - Ensures the static site is mobile-friendly and interactive.

6. **JavaScript**:
   - Adds interactivity to the website, such as dynamic content loading, form validations, and Bootstrap-based interactions.

7. **Node.js and npm (Node Package Manager)**:
   - Used in the Docker container setup to manage dependencies like Bootstrap and serve the static content if required.

These technologies come together to form a scalable, cloud-based deployment of a static website, demonstrating modern development and cloud hosting practices.

### Steps for Creating an Amazon EC2 Instance

1. **Login to AWS Management Console**:
   - Go to [AWS Management Console](https://aws.amazon.com/console/) and log in with your credentials.

2. **Navigate to EC2 Service**:
   - In the AWS dashboard, search for **EC2** in the search bar and click on **EC2** under "Services."

![image](https://github.com/user-attachments/assets/fb06ea14-e07c-4c32-8e99-0fddd4304f29)

3. **Launch a New Instance**:
   - Click on the **Launch Instances** button to create a new EC2 instance.
   
![image](https://github.com/user-attachments/assets/aaed2719-57bc-4c93-b489-263faec8f8fa)

4. **Configure the Instance**:
   - **Name and Tags**: Give your instance a name.
   - **Application and OS Images (AMI)**: Choose the **Ubuntu** free-tier eligible AMI (Amazon Machine Image). For example, select `Ubuntu Server 20.04 LTS (HVM), SSD Volume Type`.
   - **Instance Type**: Choose an instance type, such as `t2.micro` (free-tier eligible).
   
![image](https://github.com/user-attachments/assets/cbc3d90f-d97b-4f94-bfcc-5f42afda9c8d)
![image](https://github.com/user-attachments/assets/7a243085-9dd7-49e7-a44f-c07e59bb94c3)

5. **Configure Key Pair (Authentication)**:
   - Create a new key pair if you don’t already have one, or choose an existing key pair. This will be used to SSH into your instance.
   - Save the `.pem` file securely, as you will need it to connect to the instance.

![image](https://github.com/user-attachments/assets/4891cc4e-e897-4b84-88cf-67c7e995cff0)
![image](https://github.com/user-attachments/assets/e6c8d3de-2e0c-4ae2-8ef0-e85ce99b5110)

6. **Network Settings**:
   - **VPC Settings**: Use the default VPC, and choose the public subnet to ensure your instance is accessible from the internet.
   - **Security Groups**: Configure the security group to allow the necessary traffic:
     - Add a rule to allow **HTTP** traffic on port **80**.
     - Add a rule to allow **SSH** traffic on port **22**.
   
![image](https://github.com/user-attachments/assets/a661c75b-df46-4c32-8583-d1eeafe942fa)

7. **Configure Storage**:
   - Use the default storage settings, which will provide an **8 GB** root volume using **General Purpose SSD (gp2)**.
![image](https://github.com/user-attachments/assets/eaf4154a-81b0-496a-b5e7-872312762817)

8. **Review and Launch**:
   - Review the settings, and if everything looks good, click **Launch Instance**.
   
![image](https://github.com/user-attachments/assets/3d5d5676-05dd-4010-b583-d3352039e0fe)
![image](https://github.com/user-attachments/assets/634a2bf8-4267-4203-90f5-a8cf8afb0396)

9. **Connect to Your Instance**:
   - Once the instance is running, click on **View Instances** to see your newly created instance.
   - Select the instance and click on **Connect** to get the instructions for SSH connection.
   - Use the command provided to SSH into your instance:
     ```bash
     ssh -i "your-key.pem" ubuntu@your-ec2-public-ip
     ```
![image](https://github.com/user-attachments/assets/99be5c22-0025-477d-b025-cf4a8d454897)

10. **Update the Instance**:
    - After connecting via SSH, update your Ubuntu instance by running the following commands:
      ```bash
      sudo apt update
      sudo apt upgrade

![image](https://github.com/user-attachments/assets/71f11098-9c98-4fe1-a932-0d1b025f50f5)
![image](https://github.com/user-attachments/assets/5916aa45-fdcd-48bb-87d6-9a01cf88b574)
      ```

11. **Install Docker**:
    - To install Docker, use the following commands:
      ```bash
      sudo apt install docker.io
      sudo systemctl start docker
      sudo systemctl enable docker
      ```
![image](https://github.com/user-attachments/assets/bb0dfdf1-5368-43f8-92b3-6c9a0c8b4605)
![image](https://github.com/user-attachments/assets/a9035ff9-c73c-4597-9102-4e9032e81ce1)

12. **Verify Docker Installation**:
    - Run the following command to check if Docker is installed correctly:
      ```bash
      sudo docker --version
      ```
![image](https://github.com/user-attachments/assets/3e79e31f-7aa0-4d8d-a8e6-088aec5e3c32)

13. **EC2 Instance is Ready**:
    - Instance is now configured, running Ubuntu with Docker installed, and is ready for further setup, such as running your Docker container or deploying your application.

### Docker Setup and Deployment on EC2

After creating your Amazon EC2 instance and connecting via SSH, the next steps involve setting up Docker, creating a Docker container, and deploying your static website.

### Step-by-Step Process for Docker Setup and Deployment:

1. **Pull the Nginx Docker Image**:
   - Run the following command to pull the official Nginx Docker image. Nginx will act as the web server to serve your static content:
     ```bash
     sudo docker pull nginx
     ```

2. **Create a Directory for Your Static Website**:
   - Inside your EC2 instance, create a directory to store your static website content (HTML, CSS, JavaScript):
     ```bash
     mkdir ~/DockerContainer
     cd ~/DockerContainer
     ```

3. **Create HTML and Static Files**:
   - Inside the `DockerContainer` directory, create an `index.html` file and other static files such as CSS or JavaScript if needed:
     ```bash
     touch index.html
     echo "<h1>Welcome to my Dockerized Website</h1>" > index.html
     ```

4. **Create a Dockerfile**:
   - Create a `Dockerfile` to specify how Docker should set up your container. Add the following content to the `Dockerfile`:
     ```bash
     touch Dockerfile
     nano Dockerfile
     ```
     ```Dockerfile
     # Use the official Nginx image from Docker Hub
     FROM nginx:latest

     # Copy static website files to the Nginx HTML directory
     COPY . /usr/share/nginx/html
     ```

5. **Build Your Docker Image**:
   - Once your Dockerfile is created, build the Docker image using the following command:
     ```bash
     sudo docker build -t nginx-static-site .
     ```
![image](https://github.com/user-attachments/assets/d9c89a76-332d-41d1-b0cb-27983a3542d7)

6. **Run Your Docker Container**:
   - Run the Docker container to serve your static website. Bind port 80 on the EC2 instance to port 80 in the container:
     ```bash
     sudo docker run -d -p 80:80 nginx-static-site
   
![image](https://github.com/user-attachments/assets/e0b1306e-d714-47fd-8e22-b94c6bdca923)
  ```

7. **Verify the Deployment**:
   - Open your browser and navigate to `http://your-ec2-public-ip`. If everything is set up correctly, you should see the static content of your website being served by the Nginx Docker container.


![image](https://github.com/user-attachments/assets/ca7bbe43-43e9-4e36-97ad-317cd099f526)
![image](https://github.com/user-attachments/assets/6c0edfe8-4cae-44e9-9a50-8e147ea7ee6b)
![image](https://github.com/user-attachments/assets/df45049e-b5fd-4eb9-9b1d-50e82e93f2a9)

8. **Manage Your Docker Containers**:
   - You can view the list of running containers using the following command:
     ```bash
     sudo docker ps
     ```
   - To stop a container, use:
     ```bash
     sudo docker stop <container-id>
     ```

![image](https://github.com/user-attachments/assets/e753c48c-9af1-41a3-9d9b-956b11dbb442)

This concludes Part 2.