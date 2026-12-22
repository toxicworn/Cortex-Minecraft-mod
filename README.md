# Cortex

**Cortex** is a Minecraft mod that adds AI-powered assistants capable of understanding natural language commands and performing tasks in the world.

The mod is designed for **Minecraft 1.21.1** using **NeoForge**.

## Features

### AI Assistants

Cortex includes two types of assistants:

- **Cortex AI** — a survival and creative assistant. It requires materials, can take damage, and can die.
- **Cortex Almighty** — a creative-only assistant. It is invulnerable and can obtain materials without consuming resources.

### Natural Language Commands

Control your assistant using simple text commands in English.

Examples:

- `!build a house`
- `!build a bridge across the river`
- `!dig a 7x7 hole`
- `!gather 10 oak logs`
- `!bring me a sword`
- `!place torches`
- `!dig down`
- `!follow me`
- `!protect me`
- `!attack the zombie`
- `!hold a sword`
- `!craft a Create cogwheel`
- `!craft yourself a crafting table`
- `!go mining and collect 32 redstone dust`
- `!build an airship`

You can also use commands to stop, resume, or cancel ongoing tasks.

### Building System

Cortex can build structures, bridges, houses, and other constructions based on your commands.

The assistant can also use marked areas to perform tasks within specific boundaries.

### Create Integration

Cortex supports:

- Create schematics (`.nbt`)
- Create blocks and registered items
- Create addons
- Moving mechanisms, including gates, elevators, mills, and crushers

For **Create Aeronautics**, Cortex can build and glue an airship's structure. However, the player must complete the physical assembly using the Aeronautics tools.

You can find community-made schematics at:

https://createmod.com/ru/

### Controller

The Controller is a special item used to interact with assistants.

It allows you to:

- Mark construction areas.
- Set attack targets.
- Manage assistant inventories.
- Interact with nearby chests.

### LAN Support

- Only one assistant can exist on a server.
- Only the world owner can control the assistant.
- Other players do not need to install the mod.

### Customisation

You can configure:

- API key
- AI model
- Assistant nickname
- Assistant skin (PNG)

### API Usage Monitoring

Cortex monitors API usage.

When usage reaches 50%, the mod warns the player and offers to switch to a lighter model.

## Requirements

- Minecraft 1.21.1
- NeoForge
- An API key from a supported provider
- Internet connection

Create and its addons are optional.

## Installation

1. Install Minecraft 1.21.1.
2. Install NeoForge.
3. Download the Cortex mod.
4. Place the mod file into your `mods` folder.
5. Launch Minecraft.
6. Enter your API key during the first launch.

## API Setup

Cortex requires an API key to communicate with AI models.

Supported providers:

- [GroqCloud](https://console.groq.com/)
- [Google AI Studio](https://aistudio.google.com/)

**Important:** Your API key is personal. Do not share it with anyone.

## Important Notes

- Cortex uses text commands. Voice control is not supported.
- Cortex AI can die and loses its inventory upon death.
- Cortex Almighty is available only in Creative mode.
- Create Aeronautics physical assembly must be completed by the player.
- API availability depends on the selected provider and model.

## Error Handling

Cortex uses an error code system to explain problems.

Errors do not crash the game. After displaying an error, the assistant waits for the next command.

## Project Information

- **Name:** Cortex
- **Minecraft Version:** 1.21.1
- **Mod Loader:** NeoForge
- **Development Stage:** Alpha

## Links

- **Documentation:** https://toxicworn.github.io/site/
- **GroqCloud:** https://console.groq.com/
- **Google AI Studio:** https://aistudio.google.com/
- **Create Mod:** https://createmod.com/ru/

## Contact

For suggestions, bug reports, or questions:

**Email:** dev.skyshield@gmail.com
