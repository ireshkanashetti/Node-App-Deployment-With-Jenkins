# Node-app-deployment-with-jenkins:

## Node.js Deployment on Jenkins Using Freestyle Project:

Automating your Node.js application using Jenkins Freestyle Project. It covers prerequisites, repository setup, Jenkins job configuration, build commands, and optional post-build deployment.

### Prerequisites:

- Jenkins installed and running (accessible via web UI).

- Node.js and npm installed on the Jenkins build node (or use Jenkins NodeJS plugin).

- Git installed on the Jenkins build node.

- The Node.js application pushed to a Git repository (GitHub, GitLab, Bitbucket, etc.).

- (Optional) SSH access to the target server for deployment and a process manager (e.g., pm2) installed on the target server.

### Setting Up Jenkins Freestyle Project:
We will create four Jenkins freestyle jobs to automate the deployment pipeline:

- Job 1: 01-setup-env

Purpose: Install Node.js, npm, and pm2 (globally).

- Job 2: 02-node-pull

Purpose: Pull the latest source code from Git.

- Job 3: 03-install-dependency

Purpose: Install Node.js dependencies.

- Job 4: 04-deploy-node

Purpose: Deploy or start the Node.js application using pm2.

- Job-1: setup environment
- Click New Item.

- Enter name: setup-env.

- Choose Freestyle project, click OK.

![](./img/Screenshot%202025-11-05%20000448.png)

### Build Steps > Execute shell:
     sudo apt update
     sudo apt install nodejs -y
     sudo apt install npm -y
     sudo npm install -g pm2

![](./img/Screenshot%202025-11-05%20000528.png)

### Job-1: Add Post-Build Action:

- Open Job-1 (01-setup-env) → click Configure.

- Scroll to Post-build Actions section.

- Click Add post-build action → Build other projects.

- In Projects to build, enter:

### Job-2: Pull Code from GitHub:

- Go to Jenkins dashboard → click New Item.

- Enter project name:

      02-node-pull

- Select Freestyle project → click OK.

- Scroll to Source Code Management → select Git.

- Enter your GitHub repository URL:

    (https://github.com/iamtruptimane/node-js-app-CICD.git)

![](./img/Screenshot%202025-11-05%20000600.png)

### Job-2: Add Post-Build Action:

- Open Job-2 (02-node-pull) → click Configure.

- Scroll to Post-build Actions section.

- Click Add post-build action → Build other projects.

- In Projects to build, enter:

      03-install-dependency
- Click Save.

### Job-3: Install Dependencies:

- Go to Jenkins dashboard → click New Item.

- Enter project name:

      03-install-dependency
Click Save.
    
        cd /var/lib/jenkins/workspace/ node-pull-repo
        sudo npm install

![](./img/Screenshot%202025-11-05%20000632.png)

### Job-3: Add Post-Build Action:

- Open Job-3 (03-install-dependency) → click Configure.

- Scroll to Post-build Actions section.

- Click Add post-build action → Build other projects.

- In Projects to build, enter:

        04-deploy-node
Click Save.

### Job-4: Deploy Node Application:

- Go to Jenkins dashboard → click New Item.

- Enter project name:

      04-deploy-node
- Select Freestyle project → click OK.

- Scroll down to Build Steps → click Add build step → Execute shell.

- Enter the following command:

      cd /var/lib/jenkins/workspace/02-node-pull
      pm2 restart app || pm2 start app.js

Click Save.
![](./img/Screenshot%202025-11-05%20000700.png)

### Job-4: Add Post-Build Action:

- Open Job-4 (04-deploy-node) → click Configure.

- Scroll to Post-build Actions section.

- Click Add post-build action → Build other projects.

- In Projects to build, enter:

      04-deploy-node
Click Save.

### Running the Complete Pipeline:

- Go to Jenkins Dashboard.

- Click on 01-setup-env.

- Click Build Now.

- Jenkins will automatically trigger all downstream jobs in sequence:

- 01-setup-env → installs Node.js, npm, and PM2

- 02-node-pull → pulls the latest code from GitHub

- 03-install-dependency → installs project dependencies

- 04-deploy-node → deploys or restarts the Node.js application
![](./img/Screenshot%202025-11-05%20000803.png)

### Access Application:
#### open browser and go to http://<Public-IP>:3000
![](./img/Screenshot%202025-11-05%20000928.png)

### Conclusion:
- By setting up Node.js deployment on Jenkins using Freestyle projects, you have created a simple yet powerful CI/CD pipeline that automates the entire process from pulling code from the repository, installing dependencies, to deploying the application with PM2.

- This approach not only saves time and reduces human errors, but also ensures your application remains up-to-date and stable.

- While Freestyle projects are excellent for learning and quick automation, you can later upgrade to Jenkins Pipeline as Code (Declarative or Scripted) for more flexibility, scalability, and maintainability.

- With this automation in place, developers can focus more on building new features rather than managing deployments — turning ideas into live, running applications faster and more efficiently.



    
