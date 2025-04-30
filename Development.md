## Development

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

Now, you can run various aspects of the project in development.

> [!NOTE]
> Most of these commands require that you build the project beforehand. Changes in other packages do not reflect immediately as it needs to be compiled into JavaScript first.
> Run `npm run build` to build the project.

To start the addon in development mode, run the following command:

```
npm run start:addon:dev
```

To run the cloudflare worker in development mode, run the following command

```
npm run start:cloudflare-worker:dev
```

To run the frontend of the project, run the following command

```
npm run start:frontend:dev
```
