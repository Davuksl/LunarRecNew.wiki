! This RecNet replacement is made on Node.js, make sure to download it, i recommend using Node.js v22.12.0 !

[Preparing](#Preparing-and-installing)

[Configuring](#Configuring)


# Preparing and installing

## Auto install

i made a batch file called "FirstRun" run it to automatically install libs and run server

## Manual install

Open terminal and run "npm install" this will install all needed libraries
Next after you installed all modules run "node index" or "node index.js"
If you got an error and script is not running try running command "npm install chalk@^4.1.2"
And then run script again

# Configuring
## Changing names
Rename config.template.json to config.json and open it

rename LunarRecNew in "name" to your Revival project name

change description to your description

change owner to your nickname

change website if you have one

## Configuring server
"logConnections": this will log any connections to the server into terminal(use this if you don't know when your rr patch works or not)

"targetVersion": if null server will automatically change mode(it does nothing because disabling JWT tokens doesn't work properly

"customPosters": if false everything will show up as it should but if you will enable it some images will change to images from cdn/posters

"allow2016AndEarly2017": this currently not implemented completly

"clearImageCacheOnLaunch": in LunarRec it was set to true as default but i think you don't need it, this will delete every image that users shared in recroom to your recnet server

"token_signature": change this to just random letters, if anyone will get your token signature they could login to any account
