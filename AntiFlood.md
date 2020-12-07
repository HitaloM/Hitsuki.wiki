## Available Commands

### Admins only:

* `/antiflood`: Gives you current configuration of antiflood in the chat
* `/antiflood off`: Disables Antiflood

***

* `/setflood (limit)`: Sets flood limit

Replace `(limit)` with any integer, should be less than 200. When setting up, Hitsuki would ask you to send expiration time , if you dont understand what this expiration time for? user who sends specified limit of messages consecutively within this TIME, would be kicked, banned whatever the action is. if you dont want this TIME, wants to take action against those who exceeds specified limit without mattering TIME INTERVAL between the messages. you can reply to question with `0`

### Configuring the time:
2m = 2 minutes
2h = 2 hours
2d = 2 days

### Example:
* `Me:` /setflood 10
* Hitsuki Please send expiration time [...]
* `Me:` 5m (5 minutes)
DONE!

***

* `/setfloodaction (action):` Sets the action to taken when user exceeds flood limit

**Currently supported actions:**
* --ban
* --mute
* --kick

More soon™