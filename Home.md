# Dragonet C2 Setup Guide

## **Discord**

### Step 1: Create Server

Create a Discord server using [this template](https://discord.new/k2BdGKDEpQpJ).

You should see this on Discord after clicking the link:


<img src="https://i.ibb.co/YDpqjF4/Screenshot-2023-08-30-at-15-50-05.png" alt="drawing" width="1000"/>

Give your server a name and click on the "Create" button.

### Step 2: Create the Webhook

Create a Discord Webhook from **Servers Settings >> Integrations >> Webhooks**.

Name it **"Keylogger"** and set its channel to **"keylogger"**.

![Create Webhook](https://i.ibb.co/RBmNS3K/Capture.png)

Copy the webhook URL and save it somewhere as you will need it while building a backdoor.

### Step 3: Create the Bot

Create a Discord Bot from the **Discord Developer Portal**. Make sure you are connected to Discord from the web browser and head over to [this page](https://discordapp.com/developers/applications/me) and click on **"New Application."**

![New Application](https://i.ibb.co/JKg1Y9c/Capture.png)

Give your application a name and click on **"Create"**.

![Create Application](https://i.ibb.co/W5BhCvv/Capture.png)

From the settings on the left, click on **"Bot"** and then **"Add Bot."**

![Add Bot](https://i.ibb.co/zSm3Jsz/Capture.png)

Customize the bot by changing its name, avatar, etc.

![Customize Bot](https://i.ibb.co/b3YJmBq/Capture.png)

Copy the bot token and save it somewhere as you will need this for later.

Enable the 3 options from the **Privileged Gateway Intents** section.

![Gateway Intents](https://i.ibb.co/f2P9KgQ/Capture.png)

### Step 4: Invite the Bot

Invite the bot to your server. Head to the [application page](https://discord.com/developers/applications) and click on the application you just created. Then click on the **OAuth2** tab and then the **URL Generator** tab.

![URL Generator](https://i.ibb.co/x65JKxm/Capture.png)

Select the **bot** option from the scopes and the **Administrator** option from the bot permissions.

![Bot Permissions](https://i.ibb.co/qYVftpR/Capture.png)

Copy the **URL** from the bottom of the page and paste it in your browser.

![Bot URL](https://i.ibb.co/FWGSXqS/Capture.png)

Access the link you copied, and you should see the bot invitation page. From the **"Add to Server"** drop-down menu, select the server you created and click on **Continue**. You will also be asked to **Authorize** access to the bot and complete a CAPTCHA.

![Authorize Bot](https://i.ibb.co/hgqLsVB/Capture.png)

Once done, you should see your bot on your server.

### Step 5: Enable Developer Mode

Enable the developer option for your Discord account. Go to **Account Settings >> Advanced** and enable **Developer Mode**.

![Developer Mode](https://i.ibb.co/BKnvn8H/Discord-Web-Enable-Developer-Mode.png)

### Step 6: Gather the Important Info

To build a Discord-based backdoor, you will need the Bot Token, Webhook, main channel's ID, and Server ID.

If you followed the instructions, you should already have the Bot Token and Webhook saved. Now, let's get the IDs:

To get the Server ID, right-click on the server you created and click on **Copy Server ID**.

![Copy Server ID](https://i.ibb.co/yq5fqnD/Screenshot-2023-04-15-at-01-01-37.png)

To get the Channel ID, go to the main channel on the server, right-click on the channel, and **Copy Channel ID**.

![Copy Channel ID](https://i.ibb.co/fMCfrcf/Screenshot-2023-04-15-at-01-04-38.png)

Now that you have all the important info gathered, you can go ahead and build a Discord-based backdoor.

---

## **Telegram**

### Step 1: Create Bot

Go to your Telegram client and search for "BotFather".

![BotFather](https://i.ibb.co/JKXgzgH/Screenshot-2023-04-15-at-01-06-38.png)

Run the following commands in the chat:

![Bot Commands](https://i.ibb.co/tKyZnmV/Screenshot-2023-04-15-at-01-09-01.png)

In the last command result, your **bot token** should appear. Copy it and save it as you will need it to generate Telegram-based backdoors.

### Step 2: Get User Info

Next, search for "userinfobot".

![UserInfoBot](https://i.ibb.co/fq5bvVw/Screenshot-2023-04-15-at-01-09-47.png)

Send this bot the following command:

![UserInfoBot Command](https://i.ibb.co/VwrSR4m/Screenshot-2023-04-15-at-01-09-55.png)

Copy and save your **ID** as you will also need it to generate a Telegram backdoor.

---

## **GitHub**

### Step 1: Create A Private Repo

Preferably, make the repo private so that nobody else can control the target machines. Create one using [this link](https://github.com/new).

![Create Repo](https://i.ibb.co/XsNM4Z2/Screenshot-2023-04-15-at-12-09-38.png)

### Step 2: Create A Personal Access Token

Go to your account settings and scroll down until you see **Developer Settings** on the left side.

![Developer Settings](https://i.ibb.co/Z23Bnrh/Screenshot-2023-04-15-at-12-08-05.png)

Click on that, and you should see a **Personal Access Tokens** section. Click on **Fine-grained tokens**.

![Fine-grained Tokens](https://i.ibb.co/Kz9MFsh/Screenshot-2023-04-15-at-12-08-19.png)

Now create a new token:

![Create Token](https://i.ibb.co/2t06Dsd/Screenshot-2023-04-15-at-12-08-30.png)

Give it a long expiration and a unique name:

![Token Name](https://i.ibb.co/qR5rfsZ/Screenshot-2023-04-15-at-12-08-57.png)

Give it access to the repo you just created:

![Repo Access](https://i.ibb.co/fDVLQJN/Screenshot-2023-04-15-at-12-10-46.png)

Set **Repository Permissions** for **Contents** and **Pull Requests** to **read and write**. In the end, you should have the following permissions on the overview:

![Token Permissions](https://i.ibb.co/ZVFm300/Screenshot-2023-04-15-at-12-12-15.png)

Generate your token and save it, as you may not see it again. You will have to regenerate it.
