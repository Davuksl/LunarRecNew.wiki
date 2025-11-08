! This RecNet replacement is made using Node.js. Make sure to download it. I recommend using Node.js v22.12.0 !

[Preparing](#preparing-and-installing)
[Configuring](#configuring)

# Preparing and installing

## Auto install

I made a batch file called `FirstRun`. Run it to automatically install all required libraries and start the server.

## Manual install

Open your terminal and run `npm install` — this will install all required libraries.
After installation is complete, run `node index` or `node index.js`.

If you get an error and the script does not run, try running this command:

`npm install chalk@^4.1.2`

Then run the script again.

# Configuring

## Changing names

Rename `config.template.json` to `config.json` and open it.

Change `LunarRecNew` in `"name"` to your Revival project name.

Change `"description"` to your own description.

Change `"owner"` to your nickname.

Change `"website"` if you have one.

## Server configuration

`logConnections`: logs all incoming connections to the terminal (use this if you want to check when your Rec Room patch works or not).

`targetVersion`: if set to `null`, the server will automatically select a mode (currently does nothing because disabling JWT tokens does not work properly).

`customPosters`: if `false` everything displays normally. When enabled, some images will be replaced with images from `cdn/posters`.

`allow2016AndEarly2017`: currently not fully implemented.

`clearImageCacheOnLaunch`: in LunarRec this was `true` by default, but you likely do not need this enabled. This will delete every image shared by users to your RecNet server on launch.

`token_signature`: change this to random letters. If someone gets your token signature, they will be able to log into any account.