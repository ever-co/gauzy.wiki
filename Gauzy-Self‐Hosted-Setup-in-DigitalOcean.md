# DigitalOcean Droplets

We support deployment of Ever Gauzy Platform into 3 separate droplets in DigitalOcean, one Droplet for each environment (demo,stage,prod)

1. `deploy-do-droplet-pre-demo.yml` and  `.deploy/ssh/docker-compose.api.demo.pre.yml`  - those prepare DO Droplet #1 with Demo env by installing and configured nginx proxy with either CF or LetsEncrypt certificate, depending on the env var`INGRESS_CERT_TYPE=letsencrypt | cloudflare` set value
2. `deploy-do-droplet-pre-stage.yml` and  `.deploy/ssh/docker-compose.api.stage.pre.yml`  - those prepare DO Droplet #2 with Stage env by installing and configured nginx proxy with either CF or LetsEncrypt certificate, depending on the env var`INGRESS_CERT_TYPE=letsencrypt | cloudflare` set value
3. `deploy-do-droplet-pre-prod.yml` and  `.deploy/ssh/docker-compose.api.prod.pre.yml`  - those prepare DO Droplet #3 with Production environment by installing and configured nginx proxy with either CF or LetsEncrypt certificate, depending on the env var`INGRESS_CERT_TYPE=letsencrypt | cloudflare` set value
4. `deploy-do-droplet-demo.yml` - deploy DEMO env containers using Docker Compose file `.deploy/ssh/docker-compose.api.demo.template.yml` to DO Droplet #1
5. `deploy-do-droplet-stage.yml` - deploy STAGE env containers using Docker Compose file `.deploy/ssh/docker-compose.api.stage.template.yml` to DO Droplet #2
6. `deploy-do-droplet-prod.yml` - deploy PROD env containers using Docker Compose file `.deploy/ssh/docker-compose.api.prod.template.yml` to DO Droplet #3
