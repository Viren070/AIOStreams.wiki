# Deployment 

This page covers the ways that this addon can be deployed. 

## Docker

[Docker](https://docs.docker.com/get-docker/) is a quick and convenient way to run this. Official images are available at the [ghcr.io](https://github.com/Viren070/AIOStreams/pkgs/container/aiostreams) and [docker.io](https://hub.docker.com/r/viren070/aiostreams) registries

Rather than running this on a personal device, you can follow these instructions to run it on a server or VPS.
You can use a [free VPS from Oracle](https://guides.viren070.me/selfhosting/oracle) for this, or some cheap ones found on [LowEndBox](https://lowendbox.com/).

### Docker Compose

1. Download the `compose.yaml` and `.env.sample` files:

   ```bash
   curl -O https://raw.githubusercontent.com/Viren070/AIOStreams/main/compose.yaml
   curl -O https://raw.githubusercontent.com/Viren070/AIOStreams/main/.env.sample -o .env
   ```

2. Edit the `.env` file to your liking.

3. Run the following command:

   ```bash
   docker compose up -d
   ```

4. Access the addon at `http://localhost:3000` 

#### Traefik

For an easy way to get HTTPS (which is required to install Stremio addons outside of localhost), you can use Traefik as a reverse proxy.

**Requirements**:

- A domain/subdomain with a CNAME/A record pointing to the public IP of the server
- A server with ports 443 open

> [!TIP]
> You can use free domains from DuckDNS and Afraid

1. Modify your `compose.yaml` to include Traefik like so: 

```yaml
services:
  aiostreams:
    image: ghcr.io/viren070/aiostreams:latest
    container_name: aiostreams
    restart: unless-stopped
    ports:
      - 3000:3000
    env_file:
      - .env
    healthcheck:
      test: wget -qO- http://localhost:3000/health
      interval: 1m
      timeout: 10s
      retries: 5
      start_period: 10s
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.aiostreams.rule=Host(`aiostreams.example.com`)"
      - "traefik.http.routers.aiostreams.entrypoints=websecure"
      - "traefik.http.routers.aiostreams.tls.certresolver=letsencrypt"

  traefik:
    image: traefik:v3
    container_name: traefik
    restart: unless-stopped
    environment:
      - TZ=Etc/UTC # change this if needed
    ports:
      - 443:443
    command:
      - '--api=true'
      - '--api.dashboard=false'
      - '--api.insecure=false'
      - '--global.sendAnonymousUsage=false'
      - '--global.checkNewVersion=false'
      - '--log=true'
      - '--log.level=DEBUG'
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entryPoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.tlschallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.email=youremail@example.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/config/acme.json"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
      - "./traefik:/config"
    healthcheck:
      test: ["CMD", "traefik", "healthcheck", "--ping"]
      interval: 10s
      timeout: 5s
      retries: 3
```


2. Make sure you replaced the following with their actual values:
- `aiostreams.example.com`: Replace with your hostname you are using for AIOStreams
- `youremail@example.com`: Replace with your email, used for Let's Encrypt notifications

3. Then run the following command:

   ```bash
   docker compose up -d
   ```

### Compose with other addons

If you have other self-hosted addons, you'd like AIOStreams to use, fill them in in the `.env` file.

If you are looking for a more complete `compose.yaml` with more addons, you can use my template [here](https://github.com/Viren070/stremio-addons-docker-compose-template).

### Docker CLI

You can use the prebuilt images using one of the following commands:

**GitHub Container Registry**:

```
docker run -p 8080:3000 ghcr.io/viren070/aiostreams:latest
```

**Docker Hub**:

```
docker run -p 8080:3000 viren070/aiostreams:latest
```

If you would like to pass one of the [environment variables](CONFIGURING.md), you can provide the -e flag, e.g. to provide a SECRET_KEY (recommended, see [CONFIGURING.md](CONFIGURING.md) for how to generate a secret key.):

```
docker run -p 8080:3000 -e SECRET_KEY=... viren070/aiostreams:latest
```

If you don't want to use a prebuilt image, or want to build from a commit that isn't tagged with a version yet, you can build the image yourself using the following commands:

```
git clone https://github.com/Viren070/aiostreams.git
cd aiostreams
docker build -t aiostreams .
docker run -p 8080:3000 aiostreams
```



## ElfHosted (paid)

> [!NOTE]
> Use the link below to support me, 33% of your AIOStreams subscription will go to me ❤️

AIOStreams is available as a [paid product on ElfHosted](https://store.elfhosted.com/product/aiostreams/elf/viren070/). This offers you a no-hassle experience where you can expect things to "just work".

Private ElfHosted instances have Torrentio enabled, avoid ratelimits of other ElfHosted instances, and your instance itself will also have no rate limit. 

## Cloudflare Workers

> [!IMPORTANT]
> Cloudflare Workers can be considered deprecated, and it is not certain that I will maintain it. I do not recommend using this option. 
> I recommend trying Koyeb or using a private ElfHosted instance 

This addon can be deployed as a [Cloudflare Worker](https://workers.cloudflare.com/).

> [!NOTE]
> Cloudflare Workers cannot make requests to other Cloudflare Workers from the same account. If you have deployed the Stremio GDrive addon already on a Cloudflare account, the AIOStreams worker on the same account will not be able to fetch streams from your Stremio GDrive worker.

> [!WARNING]
> A Cloudflare Worker may get blocked by Torrentio. You may also encounter a build error, in which case you will have to edit the code slightly and lose the functionality of the `ADDON_PROXY` environment variable

There are 2 methods to do this. Method 2 requires you to have Git and Node.js installed, method 1 does not, and only requires a web browser and a Cloudflare account.

**Method 1**

1. Fork my GitHub repository.
2. Head to the [Cloudflare Dashboard](https://dash.cloudflare.com/sign-up/workers-and-pages), signing up for an account if needed.
3. Click the `Create` button and call your worker `aiostreams`
4. Click `Continue to project` after it's done creating
5. Go to the `Settings` tab.
6. Scroll down to the `Build` section, and click `Connect` on the Git repository option.
   - Choose your GitHub account, and the repository you created earlier when forking my repository
   - Leave the branch as main
   - Build command:
     ```bash
     npm install | npm run build
     ```
   - Deploy command:
     ```bash
     npm run deploy:cloudflare-worker
     ```
7. Click `Connect`
8. Trigger a redeployment by editing the README file at your fork (you can just add a letter and click commit changes)
9. You can find the URL for your cloudflare worker by clicking `View version` at the `Deployments` tab under the `Active deployments` section

If you get an error about the `node:sqlite` module, follow [these instructions](https://github.com/Viren070/AIOStreams/issues/32#issuecomment-2602643959), editing the code at your forked GitHub repository.

**Method 2**

1. Sign up for a [Cloudflare Account](https://dash.cloudflare.com/sign-up/workers-and-pages)
2. Install Node.js (I would recommend using package managers e.g. fnm on Windows)
3. Install Git
4. Run the following commands:

```bash
git clone https://github.com/Viren070/AIOStreams.git
cd AIOStreams
npm i
npm run build
npm run deploy:cloudflare-worker
```

If you get an error about the `node:sqlite` module, follow [these instructions](https://github.com/Viren070/AIOStreams/issues/32#issuecomment-2602643959)

#### Updating

**Method 1**

Go to your forked GitHub repository and click sync fork. This should trigger a deployment, if not follow the same steps above to redeploy.

**Method 2**

To update the addon, you can simply run the following commands to pull the latest changes, build the project, and deploy the worker.
This will update the worker with the latest changes, which may not be stable. In case, you get the build error about `node:sqlite` again, follow the instructions linked above again.

```
git pull --rebase
npm run build
npm run deploy:cloudflare-worker
```

## Heroku (paid)

> [!TIP]
> Heroku have a [student offer](https://www.heroku.com/github-students/) which gives you $13 worth of credit each month to spend for 24 months.

To deploy AIOStreams on [Heroku](https://heroku.com/), you can fork this repository, and create a new app on the [Heroku Dashboard](https://dashboard.heroku.com/), using `GitHub` as the deployment method in the `Deploy` tab, and choosing the `Node.js` buildpack in the `Settings` tab.


## Other

This addon can be deployed using some free solutions, but these should not be considered permanent solutions and can stop working at any point.

- [Hugging Face](https://huggingface.co)
    ```Dockerfile
    FROM ghcr.io/viren070/aiostreams:latest 
    ENV PORT=7860
    ```
- [Koyeb](https://koyeb.com/)
- [Render](https://render.com)

## From source

You need Node.js and git installed. Node v22 and npm v10.9 were used in the development of this project. I can not guarantee earlier versions will work.

1. Clone the project and set it as the current directory
   ```
   git clone https://github.com/Viren070/AIOStreams.git
   ```
   ```
   cd aiostreams
   ```
2. Install project dependencies
   ```
   npm i
   ```
3. Build project
   ```
   npm run build
   ```
4. Run project
   ```
   npm run start:addon
   ```
5. Go to `http://localhost:3000/configure`

You can change the `PORT` environment variable to change the port that the addon will listen on.