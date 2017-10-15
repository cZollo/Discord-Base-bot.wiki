# How to modify your code

### As this is a base bot, you can modify and add to it as you like, it is really simple to add new commands to this bot, all you have to do is go to the commands file, `/commands/` and name the file like this, `/commands/name.js`, Because we put _name.js_, if the prefix of the bot was !, to activate that command we would type !name as you named the file, name.js.

Inside that file, you have to use the following template;

```
exports.run = (client, message, args) => {
    //code goes here, example:
    message.channel.send("name: name.js");
}
```