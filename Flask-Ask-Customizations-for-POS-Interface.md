### Special States
* USER_INCOMPLETE
* NEED_ESTABLISHMENT
* STORE_CLOSED

### Decorator `user_incomplete`
When current state is USER_INCOMPLETE, all intent requests are mapped here.  If the handler cannot change this state, it will return a statement.

### Decorator `establishment_greeting_intent`
When current state is NEED_ESTABLISHMENT, Flask-Ask attempts to map the intent request to an intent handler associated with the NEED_ESTABLISHMENT state, e.g. a select establishment intent.  The 'establishment_greeting_intnet' is mapped to when no intent decorators match the intent request with state NEED_ESTABLISHMENT.
 
### Decorator `closed_greeting_intent`
When current state is STORE_CLOSED, Flask-Ask attempts to map the intent request to an intent handler associated with the STORE_CLOSED state, e.g. a select establishment intent.  The 'closed_greeting_intent' is mapped to when no intent decorators match.  This can be a simple "Come back later" statement or ask the customer to select a different establishment.
