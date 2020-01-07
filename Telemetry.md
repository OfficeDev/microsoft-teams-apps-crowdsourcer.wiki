# Telemetry

 
The Crowdsourcer Bot app logs telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/). You can go to the respective Application Insights blade of the Azure App Services to view basic telemetry about your services, such as requests, failures, and dependency errors, custom events, traces etc.
 

The Crowdsourcer Bot integrates with Application Insights to gather bot activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/).
 

Following events and traces are getting logged by Crowdsourcer Bot:


`traces`:


- Knowledge base created `Knowledgebase Id`.
 

- Knowledge base mapping created `Team Id`, `Knowledgebase Id`.
 

- Bot added to team `Conversation Id`.

 

The `customEvents` event:


 
- Basic activity info: `Event Name`, `Team Id`


- Basic user info: `UserAadObjectId`
 

 *Application Insights queries:*
 

- This query gives total number of unique users of bot.
```
customEvents
| extend User = tostring(customDimensions.User)
| summarize dcount(User)
```

- This query gives total number of teams using the bot.
```
customEvents
| extend Team = tostring(customDimensions.Team)
| summarize dcount(Team)
```

- This query gives all the CRUD operations performed by a User.
```
customEvents
| extend User = tostring(customDimensions.User)
| project name, timestamp , User
| where  User == "<<AAD objectId>>"
```

- This query gives all the CRUD operations performed in a Team.
```
customEvents
| extend User = tostring(customDimensions.User) , Team = tostring(customDimensions.Team) 
| project name, timestamp , User , Team
| where Team == "<<Team Id>>"
```

- This query gives all the CRUD operations performed by a particular user in a Team.
```
customEvents
| extend User = tostring(customDimensions.User) , Team = tostring(customDimensions.Team) 
| project name, timestamp , User , Team
| where Team == "<<Team Id>>" and User == "<<AAD objectId>>"
```