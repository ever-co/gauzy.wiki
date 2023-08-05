# Using pre-build Gauzy Server software

Please see https://github.com/ever-co/ever-gauzy/wiki/Gauzy-Server

# Setup in DigitalOcean

TODO

# Setup in CoreWeave

1. Register or Login in https://coreweave.com 
Note: at this stage, registration requires manual approval and additional approval for k8s usage!

2. SSL Certificates

- Create SSL Certificates for the domain you would like to use. We recommend using Cloudflare.com and creating an "Origin Server Certificate".
- Save the public key into `pub.txt` and the private key into `key.txt` and run the bellow commands to convert both into Base64 (Bash):

```
cat pub.txt | base64 -w0 > pub.64.txt
cat key.txt | base64 -w0 > key.64.txt
```

- Copy content from `pub.64.txt` into `INGRESS_API_CERT` and `INGRESS_WEBAPP_CERT` secrets or env vars (assuming you run both API and Web UI on the sub-domains of the same domain)

- Copy content from `key.64.txt` into `INGRESS_API_CERT_KEY` and `INGRESS_WEBAPP_CERT_KEY` Secrets or env vars

# Setup Manually on your server

It's common to setup Gauzy on some server (host, virtual-server, virtual instance in some Cloud, or even PC in your home/office) to allow one or multiple clients to connect to it (from the browser, from our desktop, or mobile apps). 

You need to setup 2 parts of the Ever Gauzy platform on your server: Gauzy API and Gauzy UI

## Gauzy API setup

Please refer first to the basic steps outlined in our main README file here: https://github.com/ever-co/ever-gauzy#quick-start. You can use our pre-built Docker images or setup Manually on your server. 

Below are some important notes in regards to a production setup.

a) make sure you setup a separate PostgreSQL DB (server or service). We recommend cloud services, such as AWS RDS (e.g. Aurora PostgreSQL), DigitalOcean PostgreSQL, or similar.

b) we recommend using [PM2](https://pm2.keymetrics.io) for production setup. Please run `yarn start:api:pm2` to run the backend APIs with PM2. It will allow a more reliable setup, possibilities to monitor your processes with https://pm2.io, etc.

c) make sure you made relevant changes in the `.env` file in the root of mono-repo or you submit correct environment variables if running Gauzy API using docker container. For example:

- if you want to expose Gauzy APIs for external connectivity, you may need to set `API_HOST` env var to `0.0.0.0`
- if you need to connect Gauzy backend to external DB, please set env vars that starts from `DB_` (e.g. `DB_TYPE=postgres`, `DB_HOST=XXX`, etc)
- you check other possible settings in the `.env.sample` file in the root of mono-repo.


## Gauzy UI Setup

Please refer first to the basic steps outlined in our main README file here: https://github.com/ever-co/ever-gauzy#quick-start. You can use our pre-built Docker images or setup Manually on your server. 

Below are some important notes in regards to a production setup.

a) For production setup we recommend hosting Gauzy UI as a static build (e.g. in AWS S3 + Cloudfront or similar) or using [PM2](https://pm2.keymetrics.io).

b) Please run `yarn start:gauzy:pm2` to run the UI hosting with PM2 on your server. It will allow a more reliable setup, possibilities to monitor your processes with https://pm2.io, etc.

c) Make sure you made relevant changes in the `.env` file in the root of mono-repo or you submit correct environment variables if running Gauzy UI using docker container. 

Probably the most important environment variable for Gauzy UI is `API_BASE_URL` which is used in the frontend as an API endpoint URL to which the frontend sends all requests. For example, when running locally, API_BASE_URL is set to http://localhost:3000 (default API endpoint), but when UI running on a separate server (or statically hosted), you most likely want to set API_BASE_URL to something like https://api.mywebsite.com (for that of course you should configure DNS, SSL Certificate, etc) or something like http://IP-OF-API-SERVER:3000 (usually for testing). 

Another important env var to expose Gauzy APIs for external connectivity is `API_HOST`, which you may want to set to `0.0.0.0`. 

d) if you run both Gauzy API and Gauzy UI, open UI in the browser, and see an error message such as "Gauzy Maintenance", it's most probably API_BASE_URL env variable is set incorrectly and as a result, the browser can't connect to correct API endpoint or the firewall on API server prevents your browser to connect to the API endpoint. To debug, open Chrome Web Tools (or similar) and check the Network tab to see where requests are sent for calls to the API (e.g. to endpoints like `http(s)://xxxxxx/api/yyyyyy`). In most cases you will be able to easily spot issues by looking into URL requests are sent and errors you get (404, 500, or some other). Please see also https://github.com/ever-co/ever-gauzy/issues/3274 for a bit more information.
