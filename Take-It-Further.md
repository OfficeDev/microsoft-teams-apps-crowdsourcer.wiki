## Scenario 1
Extend the app to include the ability for users to like or vote answer to a question

**Suggested Solution:** Include the number of votes or likes by users in metadata of the QnA pair in QnA service. The number of likes/votes can be shown as a text field in bot response card for example "This answer has been liked/voted by X users". The ability to like or vote can be through a button on the adaptive bot response card. 

**Pros:** Build on existing features. Code for CRUD operations on metadata are already used by the app.

## Scenario 2
Include a moderator persona who will validate the user responses while adding or updating a QnA pair

**Suggested Solution:** Team owners will act as moderators and will review and update individual responses. Whenever a QnA pair is added or deleted, the resulting card shown in the channel will have a Approve button alongwith Edit and Delete. Only team owners will be able to click on the button and approve the change on the QnA pair. They'll be able to modify the content before approving the change. Appropriate error message to be shown if non team members click on Approve button. Once the moderator approves it, the QnA pair will be published to the Knowledge Base. 

**Pros:** Minimal code changes required.

## Scenario 3 
Extent to use separate knowledge base for different team

**Suggested Solution:** Each team can have separate knowledge base in order to keep the crowd sourcing data limited to team members. The application once installed in team will check and create the knowledge base during first run experience.   

**Pros:** Application is designed to map team id and knowledge base id and will not require code changes for handling team mapping in azure table storage. 
