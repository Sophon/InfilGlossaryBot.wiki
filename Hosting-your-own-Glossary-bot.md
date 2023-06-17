In order to host Discord bots, you need a few things:

# 1. Create our Discord bot account
Go to https://discord.com/developers and create a new application:

![CleanShot 2023-06-17 at 02 46 52](https://github.com/Sophon/InfilGlossaryBot/assets/9089332/15848e17-9356-49da-99e6-9b91c000118c)

Now navigate to the **Bot** tab on the left:

![CleanShot 2023-06-17 at 02 49 22](https://github.com/Sophon/InfilGlossaryBot/assets/9089332/6aba0fe6-2ef4-47e4-8f5f-648adc30bb3f)

Here, you need to do three things:

1. get the bot token. Save it, you will need to add it to the python code later
2. enable **PUBLIC BOT** if not already enabled
3. enable **MESSAGE CONTENT INTENT** if not already enabled

# 2. Bot dependencies

The assumption is you have basic programming skills and can run terminal commands. The bot will need a few packages:
- discord.py
- discord-py-interactions
- discord-py-slash-command
- python-dotenv

In order to install a package, open the terminal and navigate to our project location, then type `pip install [package_name]`.

Still inside the project folder, create the file `.env`. Inside, put:
`DEV_TOKEN=your_bot_account_token`

Run `main.py` to make sure everything is running fine, the terminal output should look something like this:

![CleanShot 2023-06-17 at 02 58 57](https://github.com/Sophon/InfilGlossaryBot/assets/9089332/fbe4a4ee-2f78-468f-953c-a6eb8c4de3ff)

# 3. Get the invitation link

Go back to https://discord.com/developers, select the Bot account you created and navigate to **OAuth2** -> **URL Generator**

![CleanShot 2023-06-17 at 03 03 51](https://github.com/Sophon/InfilGlossaryBot/assets/9089332/1522a95f-2874-429d-a72c-5584794026ea)

Under **SCOPES** select **bot**. Then under **BOT PERMISSIONS**, select the middle row of **TEXT PERMISSIONS**. Finally, copy the generated link.

# 4. Host the bot

Just like us, the bot has to live somewhere and in the hearts is not a viable answer. For testing purposes, it can run on our computer. But generally, you need something more permanent. Some things I have tried:

1. https://replit.com/ - it shuts down after ~60 minutes. You can try https://uptimerobot.com/ to keep it alive but I haven't had much success.

2. https://cloud.google.com/ - the trial is free. At the moment of this writing, I haven't finished the trial yet, so the rest is uncharted territory. If you want to try GCP out, this tutorial is helpful: https://www.youtube.com/watch?v=lEKp2O7MTfY

3. self-host - you can use a Raspberry Pi and then keep running it 24/7. Since you don't need a website or anything like that, you don't need to dabble in web routing, which is a goddamn sh!tshow.

# 4. (optional) Test the bot

In order to not embarrass ourselves, we always test our sh!t before we ship our sh!t. Thankfully, I've already done that for you. But in case you're paranoid or you mucked up a previous step, it might be a good idea to invite the bot somewhere discretely and testing it out. As Leonardo DiCaprio said to Jennifer Connelly in Blood Diamond: 

`Well, off the record, I like to get kissed before I get fcked...`

____

That's it, wasn't so painful, was it?