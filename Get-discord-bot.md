## Get discord bot
Thanks to [requestrr](https://github.com/darkalfx/requestrr/wiki/Connecting-the-bot-to-Discord) for the tutorial

### **#1** Go to the [Discord Developer Portal](https://discordapp.com/developers/applications), once you've logged in, create an application:

![newapplication](https://i.imgur.com/teL01H9.png)

### **#2** Now copy the client Id found here(for step 7):

![clientid](https://i.imgur.com/cOJc3ye.png)

### **#3** Now go back in the developer portal and create a bot for the application:

![createbot](https://i.imgur.com/OesI0Kv.png)

Enable the following two presence intent settings

![presenceintents](https://i.imgur.com/Pcuz5T9.png)

### **#4** Now copy the bot token

![copybottoken](https://i.imgur.com/feHdb5f.png)

### **#5** Then paste it in `config.json` here:

`"clientToken": "your bot token"`

### **#6** Now create a new Discord server that you'll invite the bot to, go on Discord and then do this

![discordnewserver](https://i.imgur.com/7UDVZDM.png)


### **#7** Now authorize bot

Open `https://discordapp.com/oauth2/authorize?&client_id=YOURCLIENTID&scope=bot&permissions=522304`.
Simply replace **YOURCLIENTID** by the client id we made earlier.
Make sure to give the bot the following permissions:

    Read Messages
    Embed Links
    Read Message History
    Use External Emojis
    Send Messages
    Manage Messages
    Mention @everyone
    Add Reactions

### **#8** You'll end up here, simply choose the discord server you created earlier to invite the bot into it:

![invitebot](https://i.imgur.com/VFl0wva.png)

### **#9** Now that the bot has joined your server, it's time to test the bot.
