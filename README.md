# discordshiteno

Work in progress. Not usable yet.

## Goals
- Easiest Discord libary to learn in Lua
- Slash commands, buttons, and modals first
- Clear error messages

## Planned usage
local discord = require("discordshiteno")
local bot = discord.Client()

bot:on("message", function(msg)
  if msg.content == "!ping" then
    msg:reply("pong")
  end
end)

bot:run("YOUR_TOKEN")

## Install
Coming soon via lit.

## MIT
