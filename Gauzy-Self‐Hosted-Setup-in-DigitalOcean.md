# DigitalOcean Droplets

We support deployment of Ever Gauzy Platform into 3 separate droplets in DigitalOcean, one Droplet for each environment (demo,stage,prod)

1. `deploy-do-droplet-pre-demo.yml` and  `.deploy/ssh/docker-compose.api.demo.pre.yml`  - those prepare DO Droplet #1 with Demo env by installing and configured nginx proxy with either CF or LetsEncrypt certificate, depending on the env var`INGRESS_CERT_TYPE=letsencrypt | cloudflare` set value
2. `deploy-do-droplet-pre-stage.yml` and  `.deploy/ssh/docker-compose.api.stage.pre.yml`  - those prepare DO Droplet #2 with Stage env by installing and configured nginx proxy with either CF or LetsEncrypt certificate, depending on the env var`INGRESS_CERT_TYPE=letsencrypt | cloudflare` set value
3. `deploy-do-droplet-pre-prod.yml` and  `.deploy/ssh/docker-compose.api.prod.pre.yml`  - those prepare DO Droplet #3 with Production environment by installing and configured nginx proxy with either CF or LetsEncrypt certificate, depending on the env var`INGRESS_CERT_TYPE=letsencrypt | cloudflare` set value
4. `deploy-do-droplet-demo.yml` - deploy DEMO env containers using Docker Compose file `.deploy/ssh/docker-compose.api.demo.template.yml` to DO Droplet #1
5. `deploy-do-droplet-stage.yml` - deploy STAGE env containers using Docker Compose file `.deploy/ssh/docker-compose.api.stage.template.yml` to DO Droplet #2
6. `deploy-do-droplet-prod.yml` - deploy PROD env containers using Docker Compose file `.deploy/ssh/docker-compose.api.prod.template.yml` to DO Droplet #3

## Setting Up SSH Key Using SSH Key-Gen

SSH keys provide a secure way of logging into a remote server without needing to enter a password each time. Here's how you can set up SSH keys on your local machine and then add the public key to your DigitalOcean droplet.

### Generating SSH Key Pair

1. Open your terminal or command prompt.

2. Use the following command to generate an SSH key pair:

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com" 
```

Replace `"your_email@example.com"` with your email address. This command will generate a new SSH key using the provided email.

3. You will be prompted to enter a file to save the key. By default, it will save to `~/.ssh/id_rsa`. Press Enter to confirm or specify a different location.

4. You will then be prompted to enter a passphrase. It is recommended to use a passphrase, but you can also leave it blank for no passphrase. Press Enter after entering your passphrase.

5. The SSH key pair will be generated. You will see output similar to:  
``` 
Your identification has been saved in /home/your_username/.ssh/id_rsa.
Your public key has been saved in /home/your_username/.ssh/id_rsa.pub.
```

### Adding Public Key to DigitalOcean

1. Log in to your DigitalOcean account.

2. Navigate to the "Droplets" section.

3. Click on the droplet you want to connect to.

4. In the droplet's dashboard, click on the "Access" tab.

5. Scroll down to the "SSH keys" section and click on "Add SSH Key".

6. Copy the contents of your public key. You can do this by running:

```bash 
cat ~/.ssh/id_rsa.pub 
```

7. Paste the public key into the provided text box and click "Add SSH Key".

### SSH into Droplet

Now that your SSH key is added to your droplet, you can SSH into it from your terminal.

1. Open your terminal.

2. Use the following command to SSH into your droplet:

```bash
ssh username@droplet_ip_address 
```
Replace `username` with your username on the droplet, and `droplet_ip_address` with the IP address of your droplet.

3. If you set a passphrase for your SSH key, you will be prompted to enter it.

4. You are now logged into your DigitalOcean droplet via SSH.


## Installing Docker and Docker Compose on Ubuntu

### Installing Docker

To install Docker on Ubuntu, follow these steps:

#### Step 1: Update Package Index

```bash
sudo apt update
```

#### Step 2: Install Prerequisite Packages

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

#### Step 3: Add Docker's GPG Key

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

#### Step 4: Add Docker Repository to APT Sources
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```

#### Step 5: Verify Docker Installation Candidate
```bash
apt-cache policy docker-ce
```

#### Step 6: Install Docker
```bash
sudo apt install docker-ce
```

#### Step 7: Check Docker Status
```bash
sudo systemctl status docker
```

Upon successful installation, the output should show that the Docker service is active and running.
```plaintext
● docker.service - Docker Application Container Engine
     Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2020-05-19 17:00:41 UTC; 17s ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 24321 (dockerd)
      Tasks: 8
     Memory: 46.4M
     CGroup: /system.slice/docker.service
             └─24321 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```


### Installing Docker Compose
To install Docker Compose, follow these steps:

#### Step 1: Download Docker Compose
Run the following command to download Docker Compose and save it as an executable:
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

#### Step 2: Set Permissions
Set the correct permissions to make the docker-compose command executable:
```bash
sudo chmod +x /usr/local/bin/docker-compose
```

#### Step 3: Verify Installation
To ensure that Docker Compose was installed successfully, run the following command:
```bash
docker-compose --version
```

You should see output similar to this:
```plaintext
docker-compose version 1.29.2, build 5becea4c
```

This confirms that Docker Compose has been installed on your system.

You have now successfully installed Docker and Docker Compose on your Ubuntu system. You can proceed to use them to manage containers and multi-container applications efficiently.