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
Your identification has been saved in /home/your_username/.ssh/id_rsa
Your public key has been saved in /home/your_username/.ssh/id_rsa.pub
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

## Setup Docker-compose(Gauzy Api and nginx proxy) using CloudFlare own Certificate and Letsencrypt self assigned certificate

### Docker-compose(Gauzy Api and nginx proxy)CloudFlare own Certificate 

Create a directory `with-cloudflare` and within the directory create another directory called `demo`, then create a docker-compose file for the gauzy api 
`docker-compose.api.demo.template.yml`
```yaml
version: '3.8'

services:
  api:
    #container_name: api-${ENV_NAME}
    image: ghcr.io/ever-co/gauzy-api-demo:latest
    deploy:
      mode: replicated
      replicas: 2
    environment:
      API_HOST: '0.0.0.0'
      DEMO: '${DEMO:-true}'
      NODE_ENV: '${NODE_ENV:-development}'
      ADMIN_PASSWORD_RESET: '${ADMIN_PASSWORD_RESET:-}'
      API_BASE_URL: '${API_BASE_URL:-http://localhost:3000}'
      CLIENT_BASE_URL: '${CLIENT_BASE_URL:-http://localhost:4200}'
      DB_TYPE: '${DB_TYPE:-better-sqlite3}'
      DB_URI: '${DB_URI:-}'
      DB_HOST: '${DB_HOST:-}'
      DB_USER: '${DB_USER:-}'
      DB_PASS: '${DB_PASS:-}'
      DB_NAME: '${DB_NAME:-}'
      DB_PORT: '${DB_PORT:-}'
      DB_CA_CERT: '${DB_CA_CERT:-}'
      DB_SSL_MODE: '${DB_SSL_MODE:-}'
      DB_POOL_SIZE: '${DB_POOL_SIZE:-}'
      DB_POOL_SIZE_KNEX: '${DB_POOL_SIZE_KNEX:-}'
      REDIS_ENABLED: '${REDIS_ENABLED:-}'
      REDIS_URL: '${REDIS_URL:-}'
      CLOUD_PROVIDER: 'DO'
      SENTRY_DSN: '${SENTRY_DSN:-}'
      SENTRY_TRACES_SAMPLE_RATE: '${SENTRY_TRACES_SAMPLE_RATE:-}'
      SENTRY_PROFILE_SAMPLE_RATE: '${SENTRY_PROFILE_SAMPLE_RATE:-}'
      SENTRY_HTTP_TRACING_ENABLED: '${SENTRY_HTTP_TRACING_ENABLED:-}'
      SENTRY_POSTGRES_TRACKING_ENABLED: '${SENTRY_POSTGRES_TRACKING_ENABLED:-}'
      SENTRY_PROFILING_ENABLED: '${SENTRY_PROFILING_ENABLED:-}'
      AWS_ACCESS_KEY_ID: '${AWS_ACCESS_KEY_ID:-}'
      AWS_SECRET_ACCESS_KEY: '${AWS_SECRET_ACCESS_KEY:-}'
      AWS_REGION: '${AWS_REGION:-}'
      AWS_S3_BUCKET: '${AWS_S3_BUCKET:-}'
      WASABI_ACCESS_KEY_ID: '${WASABI_ACCESS_KEY_ID:-}'
      WASABI_SECRET_ACCESS_KEY: '${WASABI_SECRET_ACCESS_KEY:-}'
      WASABI_REGION: '${WASABI_REGION:-}'
      WASABI_SERVICE_URL: '${WASABI_SERVICE_URL:-}'
      WASABI_S3_BUCKET: '${WASABI_S3_BUCKET:-}'
      EXPRESS_SESSION_SECRET: '${EXPRESS_SESSION_SECRET:-}'
      JWT_SECRET: '${JWT_SECRET:-}'
      JWT_REFRESH_TOKEN_SECRET: '${JWT_REFRESH_TOKEN_SECRET:-}'
      JWT_REFRESH_TOKEN_EXPIRATION_TIME: '${JWT_REFRESH_TOKEN_EXPIRATION_TIME:-}'
      CLOUDINARY_API_KEY: '${CLOUDINARY_API_KEY:-}'
      CLOUDINARY_API_SECRET: '${CLOUDINARY_API_SECRET:-}'
      CLOUDINARY_CLOUD_NAME: '${CLOUDINARY_CLOUD_NAME:-}'
      MAIL_FROM_ADDRESS: '${MAIL_FROM_ADDRESS:-}'
      MAIL_HOST: '${MAIL_HOST:-}'
      MAIL_PORT: '${MAIL_PORT:-}'
      MAIL_USERNAME: '${MAIL_USERNAME:-}'
      MAIL_PASSWORD: '${MAIL_PASSWORD:-}'
      ALLOW_SUPER_ADMIN_ROLE: '${ALLOW_SUPER_ADMIN_ROLE:-}'
      GOOGLE_CLIENT_ID: '${GOOGLE_CLIENT_ID:-}'
      GOOGLE_CLIENT_SECRET: '${GOOGLE_CLIENT_SECRET:-}'
      GOOGLE_CALLBACK_URL: '${GOOGLE_CALLBACK_URL:-}'
      FACEBOOK_CLIENT_ID: '${FACEBOOK_CLIENT_ID:-}'
      FACEBOOK_CLIENT_SECRET: '${FACEBOOK_CLIENT_SECRET:-}'
      FACEBOOK_GRAPH_VERSION: '${FACEBOOK_GRAPH_VERSION:-}'
      FACEBOOK_CALLBACK_URL: '${FACEBOOK_CALLBACK_URL:-}'
      INTEGRATED_USER_DEFAULT_PASS: '${INTEGRATED_USER_DEFAULT_PASS:-}'
      UPWORK_REDIRECT_URL: '${UPWORK_REDIRECT_URL:-}'
      FILE_PROVIDER: '${FILE_PROVIDER:-}'
      GAUZY_AI_GRAPHQL_ENDPOINT: '${GAUZY_AI_GRAPHQL_ENDPOINT:-}'
      GAUZY_AI_REST_ENDPOINT: '${GAUZY_AI_REST_ENDPOINT:-}'
      UNLEASH_APP_NAME: '${UNLEASH_APP_NAME:-}'
      UNLEASH_API_URL: '${UNLEASH_API_URL:-}'
      UNLEASH_INSTANCE_ID: '${UNLEASH_INSTANCE_ID:-}'
      UNLEASH_REFRESH_INTERVAL: '${UNLEASH_REFRESH_INTERVAL:-}'
      UNLEASH_METRICS_INTERVAL: '${UNLEASH_METRICS_INTERVAL:-}'
      UNLEASH_API_KEY: '${UNLEASH_API_KEY:-}'
      PM2_MACHINE_NAME: '${PM2_MACHINE_NAME:-}'
      PM2_SECRET_KEY: '${PM2_SECRET_KEY:-}'
      PM2_PUBLIC_KEY: '${PM2_PUBLIC_KEY:-}'
      JITSU_SERVER_URL: '${JITSU_SERVER_URL:-}'
      JITSU_SERVER_WRITE_KEY: '${JITSU_SERVER_WRITE_KEY:-}'
      OTEL_ENABLED: '${OTEL_ENABLED:-}'
      OTEL_EXPORTER_OTLP_TRACES_ENDPOINT: '${OTEL_EXPORTER_OTLP_TRACES_ENDPOINT:-}'
      OTEL_EXPORTER_OTLP_HEADERS: '${OTEL_EXPORTER_OTLP_HEADERS:-}'
      GAUZY_GITHUB_CLIENT_ID: '${GAUZY_GITHUB_CLIENT_ID:-}'
      GAUZY_GITHUB_CLIENT_SECRET: '${GAUZY_GITHUB_CLIENT_SECRET:-}'
      GAUZY_GITHUB_APP_PRIVATE_KEY: '${GAUZY_GITHUB_APP_PRIVATE_KEY:-}'
      GAUZY_GITHUB_WEBHOOK_URL: '${GAUZY_GITHUB_WEBHOOK_URL:-}'
      GAUZY_GITHUB_WEBHOOK_SECRET: '${GAUZY_GITHUB_WEBHOOK_SECRET:-}'
      GAUZY_GITHUB_APP_NAME: '${GAUZY_GITHUB_APP_NAME:-}'
      GAUZY_GITHUB_REDIRECT_URL: '${GAUZY_GITHUB_REDIRECT_URL:-}'
      GAUZY_GITHUB_POST_INSTALL_URL: '${GAUZY_GITHUB_POST_INSTALL_URL:-}'
      GAUZY_GITHUB_APP_ID: '${GAUZY_GITHUB_APP_ID:-}'
      GAUZY_GITHUB_OAUTH_CLIENT_ID: '${GAUZY_GITHUB_OAUTH_CLIENT_ID:-}'
      GAUZY_GITHUB_OAUTH_CLIENT_SECRET: '${GAUZY_GITHUB_OAUTH_CLIENT_SECRET:-}'
      GAUZY_GITHUB_OAUTH_CALLBACK_URL: '${GAUZY_GITHUB_OAUTH_CALLBACK_URL:-}'
      JITSU_BROWSER_URL: '${JITSU_BROWSER_URL:-}'
      JITSU_BROWSER_WRITE_KEY: '${JITSU_BROWSER_WRITE_KEY:-}'
      MAGIC_CODE_EXPIRATION_TIME: '${MAGIC_CODE_EXPIRATION_TIME:-}'
      APP_NAME: '${APP_NAME:-}'
      APP_LOGO: '${APP_LOGO:-}'
      APP_SIGNATURE: '${APP_SIGNATURE:-}'
      APP_LINK: '${APP_LINK:-}'
      APP_EMAIL_CONFIRMATION_URL: '${APP_EMAIL_CONFIRMATION_URL:-}'
      APP_MAGIC_SIGN_URL: '${APP_MAGIC_SIGN_URL:-}'
      COMPANY_LINK: '${COMPANY_LINK:-}'
      COMPANY_NAME: '${COMPANY_NAME:-}'

    entrypoint: './entrypoint.prod.sh'
    command: ['node', 'main.js']
    restart: on-failure
    ports:
      - '3000'
     # '3000-3001:'${API_PORT:-3000}''
    networks:
      - overlay

volumes:
  certificates: {}

networks:
  overlay:
    driver: bridge
```

within the same `demo` directory create another docker-compose file for the nginx proxy `docker-compose.api.demo.cloudflare.pre.yml`
```yaml
version: '3.8'

services:
  nginx:
    image: nginx:latest
    volumes:
      - ./nginx.demo.pre.cloudflare.conf:/etc/nginx/nginx.conf:ro
      - ./ingress.api.crt:/etc/nginx/ssl/fullchain.pem
      - ./ingress.api.key:/etc/nginx/ssl/privkey.pem
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    networks:
      - with-cloudflare_overlay
volumes:
  certificates: {}

networks:
  with-cloudflare_overlay:
    external: true      
```
Then create the nginx config file in the same directory which will be mounted to the nginx service volume `nginx.demo.pre.cloudflare.conf`

```yaml
user nginx;
events {
    worker_connections 1024;
}
http {
    server {
        listen 80;
        server_name apidemodt.gauzy.co;

        location / {
            return 301 https://$host$request_uri;
        }
    }
    server {
        listen 443 ssl;
        server_name apidemodt.gauzy.co;

        ssl_certificate /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/privkey.pem;

        location / {
           proxy_pass http://api:3000;
        }
    }  
}
```

**NB:** the server_name must match the domain which has been configured with the certifcates 

### Docker-compose(Gauzy Api and nginx proxy) Letsencrypt self signed Certificate 
Create a directory `with-letsencrypt` and within the directory create a docker-compose file for the gauzy api 
`docker-compose.api.demo.template.yml`
```yaml
version: '3.8'

services:
  api:
    #container_name: api-${ENV_NAME}
    image: ghcr.io/ever-co/gauzy-api-demo:latest
    deploy:
      mode: replicated
      replicas: 2
    environment:
      API_HOST: '0.0.0.0'
      DEMO: '${DEMO:-true}'
      NODE_ENV: '${NODE_ENV:-development}'
      ADMIN_PASSWORD_RESET: '${ADMIN_PASSWORD_RESET:-}'
      API_BASE_URL: '${API_BASE_URL:-http://localhost:3000}'
      CLIENT_BASE_URL: '${CLIENT_BASE_URL:-http://localhost:4200}'
      DB_TYPE: '${DB_TYPE:-better-sqlite3}'
      DB_URI: '${DB_URI:-}'
      DB_HOST: '${DB_HOST:-}'
      DB_USER: '${DB_USER:-}'
      DB_PASS: '${DB_PASS:-}'
      DB_NAME: '${DB_NAME:-}'
      DB_PORT: '${DB_PORT:-}'
      DB_CA_CERT: '${DB_CA_CERT:-}'
      DB_SSL_MODE: '${DB_SSL_MODE:-}'
      DB_POOL_SIZE: '${DB_POOL_SIZE:-}'
      DB_POOL_SIZE_KNEX: '${DB_POOL_SIZE_KNEX:-}'
      REDIS_ENABLED: '${REDIS_ENABLED:-}'
      REDIS_URL: '${REDIS_URL:-}'
      CLOUD_PROVIDER: 'DO'
      SENTRY_DSN: '${SENTRY_DSN:-}'
      SENTRY_TRACES_SAMPLE_RATE: '${SENTRY_TRACES_SAMPLE_RATE:-}'
      SENTRY_PROFILE_SAMPLE_RATE: '${SENTRY_PROFILE_SAMPLE_RATE:-}'
      SENTRY_HTTP_TRACING_ENABLED: '${SENTRY_HTTP_TRACING_ENABLED:-}'
      SENTRY_POSTGRES_TRACKING_ENABLED: '${SENTRY_POSTGRES_TRACKING_ENABLED:-}'
      SENTRY_PROFILING_ENABLED: '${SENTRY_PROFILING_ENABLED:-}'
      AWS_ACCESS_KEY_ID: '${AWS_ACCESS_KEY_ID:-}'
      AWS_SECRET_ACCESS_KEY: '${AWS_SECRET_ACCESS_KEY:-}'
      AWS_REGION: '${AWS_REGION:-}'
      AWS_S3_BUCKET: '${AWS_S3_BUCKET:-}'
      WASABI_ACCESS_KEY_ID: '${WASABI_ACCESS_KEY_ID:-}'
      WASABI_SECRET_ACCESS_KEY: '${WASABI_SECRET_ACCESS_KEY:-}'
      WASABI_REGION: '${WASABI_REGION:-}'
      WASABI_SERVICE_URL: '${WASABI_SERVICE_URL:-}'
      WASABI_S3_BUCKET: '${WASABI_S3_BUCKET:-}'
      EXPRESS_SESSION_SECRET: '${EXPRESS_SESSION_SECRET:-}'
      JWT_SECRET: '${JWT_SECRET:-}'
      JWT_REFRESH_TOKEN_SECRET: '${JWT_REFRESH_TOKEN_SECRET:-}'
      JWT_REFRESH_TOKEN_EXPIRATION_TIME: '${JWT_REFRESH_TOKEN_EXPIRATION_TIME:-}'
      CLOUDINARY_API_KEY: '${CLOUDINARY_API_KEY:-}'
      CLOUDINARY_API_SECRET: '${CLOUDINARY_API_SECRET:-}'
      CLOUDINARY_CLOUD_NAME: '${CLOUDINARY_CLOUD_NAME:-}'
      MAIL_FROM_ADDRESS: '${MAIL_FROM_ADDRESS:-}'
      MAIL_HOST: '${MAIL_HOST:-}'
      MAIL_PORT: '${MAIL_PORT:-}'
      MAIL_USERNAME: '${MAIL_USERNAME:-}'
      MAIL_PASSWORD: '${MAIL_PASSWORD:-}'
      ALLOW_SUPER_ADMIN_ROLE: '${ALLOW_SUPER_ADMIN_ROLE:-}'
      GOOGLE_CLIENT_ID: '${GOOGLE_CLIENT_ID:-}'
      GOOGLE_CLIENT_SECRET: '${GOOGLE_CLIENT_SECRET:-}'
      GOOGLE_CALLBACK_URL: '${GOOGLE_CALLBACK_URL:-}'
      FACEBOOK_CLIENT_ID: '${FACEBOOK_CLIENT_ID:-}'
      FACEBOOK_CLIENT_SECRET: '${FACEBOOK_CLIENT_SECRET:-}'
      FACEBOOK_GRAPH_VERSION: '${FACEBOOK_GRAPH_VERSION:-}'
      FACEBOOK_CALLBACK_URL: '${FACEBOOK_CALLBACK_URL:-}'
      INTEGRATED_USER_DEFAULT_PASS: '${INTEGRATED_USER_DEFAULT_PASS:-}'
      UPWORK_REDIRECT_URL: '${UPWORK_REDIRECT_URL:-}'
      FILE_PROVIDER: '${FILE_PROVIDER:-}'
      GAUZY_AI_GRAPHQL_ENDPOINT: '${GAUZY_AI_GRAPHQL_ENDPOINT:-}'
      GAUZY_AI_REST_ENDPOINT: '${GAUZY_AI_REST_ENDPOINT:-}'
      UNLEASH_APP_NAME: '${UNLEASH_APP_NAME:-}'
      UNLEASH_API_URL: '${UNLEASH_API_URL:-}'
      UNLEASH_INSTANCE_ID: '${UNLEASH_INSTANCE_ID:-}'
      UNLEASH_REFRESH_INTERVAL: '${UNLEASH_REFRESH_INTERVAL:-}'
      UNLEASH_METRICS_INTERVAL: '${UNLEASH_METRICS_INTERVAL:-}'
      UNLEASH_API_KEY: '${UNLEASH_API_KEY:-}'
      PM2_MACHINE_NAME: '${PM2_MACHINE_NAME:-}'
      PM2_SECRET_KEY: '${PM2_SECRET_KEY:-}'
      PM2_PUBLIC_KEY: '${PM2_PUBLIC_KEY:-}'
      JITSU_SERVER_URL: '${JITSU_SERVER_URL:-}'
      JITSU_SERVER_WRITE_KEY: '${JITSU_SERVER_WRITE_KEY:-}'
      OTEL_ENABLED: '${OTEL_ENABLED:-}'
      OTEL_EXPORTER_OTLP_TRACES_ENDPOINT: '${OTEL_EXPORTER_OTLP_TRACES_ENDPOINT:-}'
      OTEL_EXPORTER_OTLP_HEADERS: '${OTEL_EXPORTER_OTLP_HEADERS:-}'
      GAUZY_GITHUB_CLIENT_ID: '${GAUZY_GITHUB_CLIENT_ID:-}'
      GAUZY_GITHUB_CLIENT_SECRET: '${GAUZY_GITHUB_CLIENT_SECRET:-}'
      GAUZY_GITHUB_APP_PRIVATE_KEY: '${GAUZY_GITHUB_APP_PRIVATE_KEY:-}'
      GAUZY_GITHUB_WEBHOOK_URL: '${GAUZY_GITHUB_WEBHOOK_URL:-}'
      GAUZY_GITHUB_WEBHOOK_SECRET: '${GAUZY_GITHUB_WEBHOOK_SECRET:-}'
      GAUZY_GITHUB_APP_NAME: '${GAUZY_GITHUB_APP_NAME:-}'
      GAUZY_GITHUB_REDIRECT_URL: '${GAUZY_GITHUB_REDIRECT_URL:-}'
      GAUZY_GITHUB_POST_INSTALL_URL: '${GAUZY_GITHUB_POST_INSTALL_URL:-}'
      GAUZY_GITHUB_APP_ID: '${GAUZY_GITHUB_APP_ID:-}'
      GAUZY_GITHUB_OAUTH_CLIENT_ID: '${GAUZY_GITHUB_OAUTH_CLIENT_ID:-}'
      GAUZY_GITHUB_OAUTH_CLIENT_SECRET: '${GAUZY_GITHUB_OAUTH_CLIENT_SECRET:-}'
      GAUZY_GITHUB_OAUTH_CALLBACK_URL: '${GAUZY_GITHUB_OAUTH_CALLBACK_URL:-}'
      JITSU_BROWSER_URL: '${JITSU_BROWSER_URL:-}'
      JITSU_BROWSER_WRITE_KEY: '${JITSU_BROWSER_WRITE_KEY:-}'
      MAGIC_CODE_EXPIRATION_TIME: '${MAGIC_CODE_EXPIRATION_TIME:-}'
      APP_NAME: '${APP_NAME:-}'
      APP_LOGO: '${APP_LOGO:-}'
      APP_SIGNATURE: '${APP_SIGNATURE:-}'
      APP_LINK: '${APP_LINK:-}'
      APP_EMAIL_CONFIRMATION_URL: '${APP_EMAIL_CONFIRMATION_URL:-}'
      APP_MAGIC_SIGN_URL: '${APP_MAGIC_SIGN_URL:-}'
      COMPANY_LINK: '${COMPANY_LINK:-}'
      COMPANY_NAME: '${COMPANY_NAME:-}'

    entrypoint: './entrypoint.prod.sh'
    command: ['node', 'main.js']
    restart: on-failure
    ports:
      - '3000'
     # '3000-3001:'${API_PORT:-3000}''
    networks:
      - overlay

volumes:
  certificates: {}

networks:
  overlay:
    driver: bridge
```

within the same directory create another docker-compose file for the nginx proxy `docker-compose.api.demo.letsencrypt.pre.yml`
```yaml
version: '3.8'

services:
  proxy:
    image: staticfloat/nginx-certbot
    restart: always
    environment:
      CERTBOT_EMAIL: "ever@ever.tech"
    ports:
      - "80:80"
      - "443:443"
    networks:
      - with-letsencrypt_overlay
    volumes:
      - ./demo.conf.d:/etc/nginx/user.conf.d:ro
volumes:
  certificates: {}

networks:
  with-letsencrypt_overlay:
    external: true
```
Then create the nginx config directory and within the nginx config directory create `nginx.conf` file `demo.conf.d/nginx.conf`

```yaml
server {
    listen              443 ssl;
    server_name         apidemodts.gauzy.co;
    ssl_certificate     /etc/letsencrypt/live/apidemodts.gauzy.co/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/apidemodts.gauzy.co/privkey.pem;

    location / {
        proxy_pass http://api:3000;
    }
    
}
```

**NB:** the server_name must match the domain which you want to create the self signed certificate for.


