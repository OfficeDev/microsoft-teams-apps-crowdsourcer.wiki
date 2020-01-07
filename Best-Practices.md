* **Knowledge base quality:** A good bot experience for your end users is critically depended upon the quality of your knowledge base. Please refer to this links on helpful best practices on how to set up useful knowledge bases. 

  * https://docs.microsoft.com/en-us/azure/cognitive-services/qnamaker/concepts/best-practices
  * https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/cognitive-services/QnAMaker/Concepts/best-practices.md 


**Managing user expectations:**

- Each time a team member asks a question to the bot, the question gets added in the knowledge base as an unanswered question.
- All team members will be able to update or delete a QnA pair.
- All CRUD operations on the knowledge base are queued and all the pending edits are then published to production knowledge base every 15 minutes.
- QnA pairs added directly using message actions will not have 'View details' button when selected through the messaging extension.
- Question and answer pair up to 100 and 500 characters respectively are allowed to add using Crowdsourcer bot application.  

