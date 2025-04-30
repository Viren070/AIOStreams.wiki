## Configuring

If you would like an explanation on the configuration options at the /configure page, have a look at this [guide for aiostreams](https://guides.viren070.me/stremio/addons/aiostreams) that I made.

Outside of the configuration page, the behaviour of this addon can also be changed with environment variables.  
Most users don't need to set any environment variables. However, if you do, the SECRET_KEY is the one you might want to configure. This key enables encrypted manifest URLs, which help protect your API keys.

With encryption, someone who has your manifest URL can't directly see your API keys. However, they can still install the addon using the encrypted URL. Once installed, they can view API keys within other addons' URLs that are contained within AIOStreams' responses, as most addons don’t encrypt their manifest URLs.

### Environment Variables

Please see the [sample .env file](https://github.com/Viren070/AIOStreams/blob/main/.env.sample) (or the outdated [CONFIGURING.md](https://github.com/Viren070/AIOStreams/blob/main/CONFIGURING.md)) for a list of environment variables that can be set.

Below, you can find how to set environment variables for the different methods of deployment.

### Cloudflare Workers

Unfortunately, it is not currently possible to set environment variables for this addon on a Cloudflare Worker. You will have to modify the code directly. You can look in `packages/utils/src/settings.ts` to change the default values.

### Local

You can set environment variables using a .env file in the root of the project.

```
ADDON_NAME=AIOStreams
ADDON_ID=aiostreams.viren070.com
PORT=3000
SECRET_KEY=your_secret_key
COMET_URL=https://comet.elfhosted.com/
...
```