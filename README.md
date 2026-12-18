# discord-bot-starter

A clean starting point for Discord bots using **discord.js v14** and slash commands.
Every file in `commands/` is loaded automatically.

## Features
- Automatic command loader
- Slash command registration script (global or per server)
- Central error handling
- Example commands: `/ping`, `/userinfo`

## Setup
1. Create an application at the [Discord Developer Portal](https://discord.com/developers/applications) and add a bot.
2. Copy `.env.example` to `.env` and fill in `DISCORD_TOKEN` and `CLIENT_ID`.
3. Install and run:

```bash
npm install
npm run deploy   # register slash commands
npm start        # start the bot
```

## Add a command
Create `commands/hello.js`:

```js
const { SlashCommandBuilder } = require('discord.js');

module.exports = {
  data: new SlashCommandBuilder().setName('hello').setDescription('Says hello'),
  async execute(interaction) {
    await interaction.reply('Hello!');
  },
};
```

Then run `npm run deploy` again.

## License
MIT
