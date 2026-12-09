# Vervium CloudAI

## 1. Install Node.js and npm

Use **Node.js 24 LTS** to match the repository's Mise configuration. npm comes with the Node.js installer. [npm installation guide](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm/)

Open the Node.js download page and select version **24.x** and your operating system. [Official Node.js downloads](https://nodejs.org/en/download)

- **macOS**. Download and run the `.pkg` installer. Choose ARM64 for Apple silicon or x64 for an Intel Mac if prompted.
- **Windows**. Download and run the `.msi` installer. Keep npm selected in the installer.
- **Linux or WSL**. Select Linux and choose a version manager such as `nvm` on the download page. Follow the generated installation commands in your Linux terminal and install Node.js 24.

Open a new terminal after installing. Check that both commands print a version number. `node --version` should start with `v24.`.

```sh
node --version
npm --version
```

## 2. Install the app dependencies

If you need a copy of this repository, clone it or download and extract its ZIP from GitHub. Open the repository folder in VS Code and use **Terminal → New Terminal**. From the repository root, run the following commands.

```sh
cd app
npm install
```

`npm install` reads `package.json` and installs Express and EJS into `app/node_modules`. If your terminal is already in `app`, run `npm install` directly.

## 3. Start and open the app

From the `app` directory, run `npm start`. The `start` script in `package.json` runs `node app.js`.

```sh
npm start
```

When the terminal prints `Listening on port 8080`, open the local homepage. You should see the Vervium CloudAI page with three metrics. [Open the app](http://localhost:8080)

Keep the terminal open while using the app. Press **Ctrl+C** to stop the server and run `npm start` again to restart it.

## Troubleshooting

- If `node` or `npm` is unavailable, reopen your terminal after installing Node.js. For a VS Code terminal, restart VS Code if needed and check the version commands again.
- If npm cannot find `package.json` or reports a missing `start` script, check that your terminal is in the `app` directory and try again.
- If port 8080 is busy, run `PORT=3000 npm start` on macOS, Linux, or WSL. In Windows PowerShell, set `$env:PORT = "3000"` and then run `npm start`. [Open the app on port 3000](http://localhost:3000)

## How the app works

- [`app.js`](app.js) creates the Express server and configures EJS as its template engine. When the browser requests `/`, Express passes the hard-coded `metrics` object to the `hello` template and sends the rendered HTML. The server uses the `PORT` environment variable when set and defaults to `8080`.
- [`package.json`](package.json) declares the `start` script and the Express and EJS dependencies. The `"type": "module"` setting lets Node.js use `import` in `app.js`.
- [`views/hello.ejs`](views/hello.ejs) defines the homepage. Expressions such as `<%= metrics.synergy %>` insert values from the `metrics` object into the HTML.
