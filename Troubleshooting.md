# General template issues

**Generic possible issues**

There are certain issues that can arise that are common to many of the app templates. Please check [here](https://github.com/OfficeDev/microsoft-teams-stickers-app/wiki/Troubleshooting) for reference to these.

**Problems deploying to Azure**

**1. Error when attempting to reuse a Microsoft Azure AD application ID for the bot registration**

Bot is not valid. Errors: MsaAppId is already in use.

- Creating the resource of type Microsoft.BotService/botServices failed with status "BadRequest"

This happens when the Microsoft Azure application ID entered during the setup of the deployment has already been used and registered for a bot.

**Fix**

Either register a new Microsoft Azure AD application or delete the bot registration that is currently using the attempted Microsoft Azure application ID.

**2. QnA Maker service endpoint key is not available using ARM deployment template**

Error : Tried to generate End point keys. 

This happens when the QnA Maker app service does not start on time and hence endpoint keys do not get generated even after multiple deployment attempts.  

**Fix**
Delete the existing resources and retry the entire deployment again using ARM template. It is recommended to select higher SKUs app service plan. 

**3. Error on bot installation in channel, instead of a welcome message.**

Error : Sorry, it looks like something went wrong.

This could happen if Azure function has failed to run correctly during startup and/or the bot is installed before azure function set up is completed. 

**Fix**
* Please wait for 15 minutes until the Azure function new iteration spun up and create the Knowledge base in QnA Maker.
* If the issue still persists, please check the Azure functions 'Monitor' blade to get more information related to error or go to storage account > fileshares > logfiles > applications > functions > function name > log traces 

**Didn't find your problem here?**

Please, report the issue [here](https://github.com/OfficeDev/microsoft-teams-crowdsourcer-app/issues/new)
  
