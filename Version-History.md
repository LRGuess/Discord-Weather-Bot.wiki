This is an explanation of all of the iterations the weather bot has gone through and the main points for all of them.
Any secrets that are visible in diffs or commits are now invalidated and useless to you if you try to steal them!

To read this section:
- Bullet points represent the additions to the bot that occurred on that commit / day.  

> ▶ These are commits, usually to display the order the changes took place.  
Example:  
> ▶ Explanation for commit 1  
> ▶ Explanation for commit 2   
> ▶ Explanation for commit 3  

## Version 2.5.0 - "The Classic"

![Static Badge](https://img.shields.io/badge/V%202.5-4f0094) ![Static Badge](https://img.shields.io/badge/Unsupported-a60008)

![Static Badge](https://img.shields.io/badge/Nov_15,_2023-c75a00) - ![Static Badge](https://img.shields.io/badge/Apr_2nd,_2024-c75a00)

[Version 2.5.0](https://github.com/LRGuess/Discord-Weather-Bot/tree/Version-2.5.0-TheClassic), also known as "The Classic" is the oldest version of the Weather Bot, and has lost support permanently. This version was the very first version of weatherbot, with very basic functionality and barley any support. It used very old versions of dependencies, and was not very usable. Support for Version 2.5.0 ended in April of 2024, and development for a more modernized version of command usage started on April 6th, 2024. We will go through the [commits](https://github.com/LRGuess/Discord-Weather-Bot/commits/Version-2.5.0-TheClassic/) and capabilities of this version below.

***


### Nov 15, 2023
![Static Badge](https://img.shields.io/badge/c18fed6-008dce)

[c18fed6](https://github.com/LRGuess/Discord-Weather-Bot/commit/c18fed69f33aa8c6cca4c552f481d1021b34b8d2) is the very first commit to the weatherbot project, and contained barebone functionality to the weatherbot. 
At this stage, the bot could: 
- Send the weather, wind, humidity, alerts, and sun times.
- It could send daily updates.
- Had very basic database, dictionary, to store user units, location, and daily updates.
- Set location, unit, and info command. 
- Format command did nothing

The bot used command prefixes, not application commands, so lacked a lot of user friendliness. The Discord token and API keys were also hard coded, providing a lot of security vulnerabilities.  
The current form of storing data is very bad, as every time the python script would get stopped and re-run all the data would get lost.  

Commits:  
> ▶ Added initial main.py

***

### Nov 17, 2023
![Static Badge](https://img.shields.io/badge/19a659c-008dce) ![Static Badge](https://img.shields.io/badge/f8d6db5-008dce) ![Static Badge](https://img.shields.io/badge/d202c99-008dce) ![Static Badge](https://img.shields.io/badge/eaf75a0-008dce) ![Static Badge](https://img.shields.io/badge/818039a-008dce)

This series of commits were committed to fixing the hard coded secrets, moving them to two separate txt files. This will be moved to an env in the future, but is done like this for now.

- Removed Hard-Coded secrets
- Created txt's for the secrets
- Created a .gitignore for the whole repo

Commits:  
> ▶ Created two txt files for secrets and added reading capabilities to the bot script.   
> ▶ Added .gitignore in relation.   
> ▶ Deleted API txt from repo  
> ▶ Deleted Token txt from repo  
> ▶ Moved .gitignore to globalize it  

***

### Nov 19, 2023
![Static Badge](https://img.shields.io/badge/462261d-008dce) ![Static Badge](https://img.shields.io/badge/d49e3a5-008dce)

Commit [462261d](https://github.com/LRGuess/Discord-Weather-Bot/commit/462261dd4840522ef57d99e2c45ce69031391034) and [d49e3a5](https://github.com/LRGuess/Discord-Weather-Bot/commit/462261dd4840522ef57d99e2c45ce69031391034) provide two small additions to the bot code:
- Adding Licence
- Adding the Profile Icon to the repository

The licence was injected into the top of the python script to prevent misuse of the bot code. The profile icon was added to prevent loss of the file.

Commits:  
> ▶ Add Licence  
> ▶ Add Icon  

***

### Nov 20, 2023
![Static Badge](https://img.shields.io/badge/16f4624-008dce) ![Static Badge](https://img.shields.io/badge/9e76f1b-008dce) ![Static Badge](https://img.shields.io/badge/8f316b9-008dce) ![Static Badge](https://img.shields.io/badge/b77e8c7-008dce) ![Static Badge](https://img.shields.io/badge/2d29c3f-008dce) ![Static Badge](https://img.shields.io/badge/3751335-008dce)

The Nov 20 commits were a series of commits making the repo more community friendly and adding GitHub workflow files in an attempt to run the bot through that (it did not work lol)

- Created README
- Added licence and website link to README
- Added and modified GitHub workflow files

Please note that the bot does not run on GitHub workflows, and that this was a failed attempt at hosting the bot. 

Commits:  
> ▶ Added a single empty line ( ¯\_(ツ)_/¯ )  
> ▶ Created the README with licence  
> ▶ Added a link to the website in the README  
> ▶ Created GitHub workflow yml file  
> ▶ Updated the workflow yml file  
> ▶ Changed to python 3.12 for workflow

***

### Nov 28, 2023
![Static Badge](https://img.shields.io/badge/928c7e8-008dce)

In this small update the secrets were hard-coded back for testing purposes and preparing to move to an env. It as simply easier to change the token constantly as hard coded and then invalidate it later. 
 
- Re Hard-Coded secrets

Commits:  
> ▶ Removed txt's and hard coded secrets

***

### Dec 8th, 2023
![Static Badge](https://img.shields.io/badge/f395986-008dce)  

In the first December update, the biggest change was the addition of intents. Intents are used in discord as a sort of permissions modifier, stating what your bot wants to be permitted to do. 

- Changed token
- Added default discord intents

Commits:  
> ▶ Added intents and changed token

***

### Dec 24, 2023
![Static Badge](https://img.shields.io/badge/4481a8c-008dce) 

The Christmas Eve update brought a pretty large change into the bot's code: instead of using regular commands, the commands are registered in a cog. This simply brings greater organization into the bot's backend and makes registering commands a bit better.

- Changed command prefix from '!' to '/'
- Moved all commands into a cog to load when connecting

Commits:  
> ▶ Moved commands into cog and changed prefix

***

### Dec 25, 2023
![Static Badge](https://img.shields.io/badge/041e69c-008dce) 

The Christmas update holds 2 very small changes. It fixes a small bug from the lack of setting the dictionaries in the cog, and adds an import to attempt to start the use of slash commands. 

- Adds import for discord_slash
- Fixes lack of dictionary setting in the cog

Commits:  
> ▶ Added slash imports and fixed dictionaries

***

### Dec 26, 2023
![Static Badge](https://img.shields.io/badge/f590c73-008dce) 

In this commit, we find out the the package import is wrong for slash commands and try to fix it.

- *Attempted* to fix slash commands package import
- Creation of workspace .vscode settings.json

Commits:  
> ▶ Change to slash command import

***

### March 29th, 2024
![Static Badge](https://img.shields.io/badge/0189156-008dce) ![Static Badge](https://img.shields.io/badge/90ca1b2-008dce) ![Static Badge](https://img.shields.io/badge/bb1911f-008dce) ![Static Badge](https://img.shields.io/badge/1e7d064-008dce) ![Static Badge](https://img.shields.io/badge/d9523e0-008dce) ![Static Badge](https://img.shields.io/badge/ae869a4-008dce) ![Static Badge](https://img.shields.io/badge/3a3396d-008dce) ![Static Badge](https://img.shields.io/badge/7d35426-008dce) ![Static Badge](https://img.shields.io/badge/08054fa-008dce) ![Static Badge](https://img.shields.io/badge/7349b0f-008dce) ![Static Badge](https://img.shields.io/badge/4315793-008dce) 

Now, this was a plentiful day. Much happened during this series of commits. The biggest thing is that we created another file, separate from main.py, to develop slash commands seperatly from the old code as to not lose progress if something goes wrong.  

Workspace:  
- Modified Settings.json
- Removed slash commands import from main.py and created slashUpdate.py

SlashUpdate.py (newly created):  
- Removed the use of cogs to register commands as it was old way to do it and the need for cogs in newer versions is no longer required
- Converted the bot to a proper command tree to accommodate newer versions. 
- Fixed bug with missing `: str` at the end of string parameters in commands.  
- Fixed bug with sending a daily update to DM's 
- Implemented `ctx.followup.send` instead of `ctx.send` to accommodate newer versions. 

In the series of commits, we tried to use `ctx.repond` at one point but this did not work, and was fixed in the very last commit of the day.

Commits:  
> ▶ Modified workspace Settings.JSON  
> ▶ Made a new file (slashUpdates) to develop slash commands separately.  

**slashUpdates.py** 
  
> ▶ Removed cog system in slashUpdates.py  
> ▶ Modified the on_ready event in regrades to removal of cog system  
> ▶ Implemented a command tree for easier usage and development of bot  
> ▶ Fixed missing `: str` in the declaration of location parameters in all commands  
> ▶ Fixed missing `: str` in the declaration of unit and time parameters  
> ▶ Fixed missing `: str` in the declaration of format parameter  
> ▶ Attempted using `ctx.respond`, but does not work. Fixed below  
> ▶ Small bugfix where we forgot to replace `bot.get_user` with `client.get_user`  
> ▶ Uses `ctx.followup.send` instead of `ctx.send` or `ctx.respond`. Also made variable nicer and more readable

***

### March 30, 2024
![Static Badge](https://img.shields.io/badge/a7a7ba2-008dce) ![Static Badge](https://img.shields.io/badge/1128dc4-008dce) ![Static Badge](https://img.shields.io/badge/5b0319f-008dce) ![Static Badge](https://img.shields.io/badge/946a091-008dce) ![Static Badge](https://img.shields.io/badge/8b1b578-008dce) ![Static Badge](https://img.shields.io/badge/fe802dd-008dce) ![Static Badge](https://img.shields.io/badge/d1c6f59-008dce) ![Static Badge](https://img.shields.io/badge/707cd45-008dce) ![Static Badge](https://img.shields.io/badge/d24188a-008dce) ![Static Badge](https://img.shields.io/badge/aa23b39-008dce) ![Static Badge](https://img.shields.io/badge/46e1742-008dce) ![Static Badge](https://img.shields.io/badge/45a9e6f-008dce) ![Static Badge](https://img.shields.io/badge/889aa6d-008dce) ![Static Badge](https://img.shields.io/badge/6dd6d81-008dce) ![Static Badge](https://img.shields.io/badge/519aca1-008dce) ![Static Badge](https://img.shields.io/badge/72ce17a-008dce)

The March 30th commit bomb was a large one, filled mainly with bug fixes for the slash update version of the bot. This update also finally moved the hard-coded kays to a `.env` file, preventing multiple security vulnerabilities. The main attraction is each command received a bug fix ensuring full functionality and preventing possible errors. 

- Prefix for main.py, (original code) changed back to '!' from '/'
- Fixed Webhook error
- Added `ctx.response.defer()` to prevent failed interaction and command stalling
- Removed useless commands
- Fixed bugs for all commands
- Added a help command
- Fixed deprecated functions
- Moved secrets to a `.env` file

Commits:  
> ▶ Changed command prefix to `!` in the original `main.py`  
> ▶ Fixed a 404 Unknown Webhook error  
> ▶ Implemented `ctx.followup.send` in command as a fix  
> ▶ Removed useless test command  
> ▶ Moved to `ctx.followup.send` in command: `/setlocation`  
> ▶ Moved to `ctx.followup.send` in command: `/setunit` and acknowledged command with `ctx.response.defer`  
> ▶ Moved to `ctx.followup.send` in commands: `/wind` and `/dailyupdate`and acknowledged command with `ctx.response.defer`  
> ▶ Moved to `ctx.followup.send` in command: `/humidity` and acknowledged command with `ctx.response.defer`  
> ▶ Moved to `ctx.followup.send` in command: `/forecast` and acknowledged command with `ctx.response.defer`, this command still requires work at this stage  
> ▶ Moved to `ctx.followup.send` in command: `/suntimes` and acknowledged command with `ctx.response.defer`. Note: chagned command name from `/sun` to `/suntimes`  
> ▶ Moved to `ctx.followup.send` in command: `/alerts` and acknowledged command with `ctx.response.defer`  
> ▶ Moved to `ctx.followup.send` in command: `/format` and acknowledged command with `ctx.response.defer`  
> ▶ Moved to `ctx.followup.send` in command: `/about` and acknowledged command with `ctx.response.defer`. Also updated content and changed name from `/weatherbotinfo` to `/about`  
> ▶ Added `/help` command  
> ▶ Fixed Deprecated function in `/suntimes`  
> ▶ Created .env, moved secrets, and updated `.getignore` accordingly

***

### Apr 2nd, 2024
![Static Badge](https://img.shields.io/badge/79fdd3a-008dce) ![Static Badge](https://img.shields.io/badge/806a08b-008dce)

This was the very last commits of Version 2.5.0, with one bugfix and a refactoring commit. We fixed an issue with timezones, and made sure to mention the timezone in the `/suntimes` command. 

- Fixed timezone bug and displays timezone to the user
- Refactored code

In the very last commit, we deleted the `slashUpdate.py` file to move it to a differant branch. The 2.5.0 branch now only contains the old `main.py` code and development for slash commands continued onto the next branch.

> ▶ Fixed timezone bug  
> ▶ Refactored code to remove `slashUpdate.py`

***
