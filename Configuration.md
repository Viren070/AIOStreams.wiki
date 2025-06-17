## Configuring

If you would like an explanation on the configuration options at the /configure page, have a look at this [guide for aiostreams](https://guides.viren070.me/stremio/addons/aiostreams) that I made.

Outside of the configuration page, the behaviour of this addon can also be changed with environment variables.  
Most users don't need to set any environment variables. However, if you do, the SECRET_KEY is the one you might want to configure. This key enables encrypted manifest URLs, which help protect your API keys.

With encryption, someone who has your manifest URL can't directly see your API keys. However, they can still install the addon using the encrypted URL. Once installed, they can view API keys within other addons' URLs that are contained within AIOStreams' responses, as most addons don’t encrypt their manifest URLs.

### Environment Variables

Please see the [sample .env file](https://github.com/Viren070/AIOStreams/blob/main/.env.sample) for a list of environment variables that can be set.


Some methods of deployments will allow a .env file (like Docker), which is recommended in order to keep things organised. Simply take the sample .env linked above and fill in the values as necessary

Others may require you to manually add the name and value for each environment variable separately in the settings for the deployment.