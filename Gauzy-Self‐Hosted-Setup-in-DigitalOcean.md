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

