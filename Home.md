# Manage qbittorrent-webui by discord bot

## Installtion (pm2)
* ### Install nodejs
`wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash`

`source ~/.profile`

`nvm install stable`

`npm install pm2 -g`

* ### Clone Code

`git clone https://github.com/lushdog/discord-qbit.git`

`cd discord-qbit`

`npm install`

* ### Configuration

`cp config.example.json config.json`

Then edit the config.json, add your qbittorrent info and discord bot token.

* ### Run

`pm2 start index.js --name discord-qbit`

* ### Stop

`pm2 stop discord-qbit`

* ### Restart

`pm2 restart discord-qbit`

## Installtion (docker)

## Get discord bot

### **#1** Go to the [Discord Developer Portal](https://discordapp.com/developers/applications), once you've logged in, create an application:

![newapplication](https://i.imgur.com/teL01H9.png)

### **#2** Now go back in the developer portal and create a bot for the application:

![createbot](https://i.imgur.com/OesI0Kv.png)

Enable the following two presence intent settings

![presenceintents](https://i.imgur.com/Pcuz5T9.png)

### **#3** Now copy the bot token

![copybottoken](https://i.imgur.com/feHdb5f.png)

### **#4** Then paste it in `config.json` here:

`"clientToken": "your bot token"`
