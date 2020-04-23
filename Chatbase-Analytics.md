Chatbase tracking is based on sending “Messages” for which there are two “types”: “user” and “agent” representing requests and responses.

Alexa does not share the full text of what the user says when using Alexa Slots in the IMs, so here we encode the message text for each matched slot with the string: “\<Slot Name\>: User Said: \<speech recognized text\>”.

Chatbase has a tracking id for each “bot.” Best to have a dedicated bot for each brand.