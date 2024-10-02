# DragonetC2 Wiki
<h1 align="center">
  <br>
  <a href="https://github.com/V31L0X1/"><img src="https://i.imgur.com/lk8k6L0.png" width=600 weigth=500 alt="Dystopia"></a>
  <br>
  Dragonet
  <br>
</h1>

<h4 align="center">Dragonet Command and Control</h4>

<p align="center">
    <img src="https://img.shields.io/badge/Backdoor_Platform-blue">
    <img src="https://img.shields.io/badge/Version-2.0.0-blue">
    <img src="https://img.shields.io/badge/Go-1.23.1-blue">
</p>

---

Welcome to the DragonetC2 Wiki! This page serves as a comprehensive guide for understanding, setting up, and using the DragonetC2 Discord-based Command and Control (C2) backdoor.

## Table of Contents

1. [Introduction](#introduction)
2. [Features](#features)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Usage](#usage)
6. [Command Reference](#command-reference)
7. [Advanced Features](#advanced-features)
8. [Troubleshooting](#troubleshooting)
9. [Security Considerations](#security-considerations)
10. [Contributing](#contributing)
11. [Frequently Asked Questions](#frequently-asked-questions)

## Introduction

DragonetC2 is an advanced Discord-based Command and Control (C2) backdoor written in Go. It provides a covert way to control and gather information from a target system using a Discord bot interface. This project is designed for educational purposes to demonstrate modern backdoor techniques and should only be used ethically and legally.

**⚠️ DISCLAIMER: This tool is for educational purposes only. The authors do not condone or support any malicious use of this software. Use responsibly and only on systems you own or have explicit permission to test.**

## Features

DragonetC2 offers a wide range of features for remote system control and information gathering:

- Discord-based command and control
- Remote command execution
- File upload and download capabilities
- Screenshot capture
- System information gathering
- Persistence mechanisms
- Location tracking
- Process listing
- Directory navigation
- Wallpaper changing

## Installation

To set up DragonetC2, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/V31L0X1/DragonetC2.git
   cd DragonetC2
   ```

2. Install the required Go dependencies:
   ```bash
   go get github.com/bwmarrin/discordgo
   go get github.com/kbinani/screenshot
   go get github.com/shirou/gopsutil/cpu
   go get modernc.org/sqlite
   go get golang.org/x/sys/windows
   go get github.com/shirou/gopsutil/process
   go get github.com/reujab/wallpaper
   go get github.com/TheTitanrain/w32
   go get github.com/ShellCode33/VM-Detection/vmdetect
   ```

3. Create a Discord bot and obtain the bot token:
   - Go to the [Discord Developer Portal](https://discord.com/developers/applications)
   - Create a new application
   - Go to the "Bot" section and create a bot for your application
   - Copy the bot token

4. Replace `BOT_TOKEN` and `CHANNEL_ID` in `main.go` with your Discord bot token and the ID of the channel you want to use for C2 communication.

5. Build the project:
   ```bash
   go build -ldflags="-w -s -H=windowsgui"
   ```
6. Use the builder.py Python script to automate the above.
   ```bash
   python3 builder.py
   
   [+] > use discord
   [+] > set guild-id <Your Discord Channel-ID>
   [+] > set bot-token <Your Discord Bot Token>
   [+] > show
   [+] > build
   ```

## Configuration

The main configuration for DragonetC2 is done in the `main.go` file. Here are the key elements to configure:

- `BOT_TOKEN`: Your Discord bot token
- `CHANNEL_ID`: The ID of the Discord channel for C2 communication
- `myChannelId`: This is set dynamically when the bot creates a new channel for the session

You can also modify other parameters such as the session ID format, the embed message structure, and the commands available to the bot.

## Usage

1. Run the compiled executable on the target system.
2. The bot will connect to the specified Discord channel and create a new channel for the session.
3. Use the Discord interface to send commands and interact with the target system.

When the bot connects, it will send an embed message with system information, including:

- Current working directory
- Time of connection
- IP address
- System architecture (32/64-bit)
- Hostname
- Operating system
- Username
- CPU information
- Admin status
- VM detection

## Command Reference

DragonetC2 supports both text commands and slash commands:

### Text Commands

- `🏃‍♂️ <command>`: Runs a system command
- `📸`: Takes a screenshot of all displays
- `👇 <file>`: Uploads a specified file from the target system
- `☝️ <path>`: Downloads the attached file to the specified path on the target system
- `💀`: Shuts down the bot
- `!help`: Displays the help menu

### Slash Commands
- `/cmd <command>`: Runs a system command
- `/powershell <command>`: Runs a PowerShell command
- `/screenshot`: Takes a screenshot of all displays
- `/download <file>`: Downloads a specified file from the target system
- `/upload <url> <path>`: Uploads a file from a URL to a specified path on the target system
- `/location`: Retrieves the current IP location
- `/cd <path>`: Changes the working directory
- `/ls [path]`: Lists directory contents
- `/process`: Lists all running processes
- `/persistent`: Makes the agent persistent on the target machine
- `/creds`: Retrieve Chrome credentials on the target machine
- `/wallpaper <url>`: Changes the desktop wallpaper
- `/keylogger start`: Start a keylogger on the target machine
- `/keylogger stop`: Stop the keylogger on the target machine
- `/terminate`: Shuts down the bot
- `/shutdown`: Shuts down the bot
- `/help`: Displays the help menu

## Advanced Features

### Persistence

The `/persistent` command enables persistence on Windows systems by:
1. Copying the backdoor to the AppData folder
2. Adding a registry key to run the backdoor at startup

### Screenshot Capture

The screenshot feature uses the `screenshot` library to capture images from all connected displays. These are saved as temporary files and then sent to the Discord channel.

### Process Listing

The `/process` command provides a list of all running processes on the target system, giving you insight into the system's current state.

### Wallpaper Changing

The `/wallpaper` command allows you to change the desktop background of the target system by providing a URL to an image.

## Troubleshooting

If you encounter issues:

1. Ensure your Discord bot token is correct and the bot has necessary permissions.
2. Check that the channel ID is correct and the bot has access to it.
3. Verify that all required Go dependencies are installed correctly.
4. If commands aren't working, ensure the bot has appropriate permissions in the Discord server.

## Security Considerations

- The bot token and channel ID are hardcoded in the binary. If the binary is obtained by unauthorized parties, they could potentially take control of the bot.
- This tool can be detected by antivirus software. It should only be used for educational purposes on systems you own or have permission to test.
- All actions performed using this tool should comply with relevant laws and regulations.

## Contributing

Contributions to improve DragonetC2 are welcome. Please follow these steps:

1. Fork the repository
2. Create a new branch for your feature
3. Commit your changes
4. Push to your branch
5. Create a new Pull Request

Please adhere to ethical guidelines and use this project responsibly.

## Frequently Asked Questions

Q: Is this tool legal to use?
A: The legality depends on how it's used. It's legal for educational purposes or on systems you own, but using it without permission on others' systems is illegal.

Q: Can this tool be detected by antivirus software?
A: Yes, most antivirus software will detect this as malicious. It's designed for educational purposes and simulates real malware behavior.

Q: How can I extend the functionality of DragonetC2?
A: You can add new commands by modifying the `slashCommandHandler` function in `main.go`. Be sure to also register new slash commands in the `registerSlashCommands` function.

Remember, this tool is for educational purposes only. Always use technology responsibly and ethically.
