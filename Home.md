### PWA Signup Plans

#### Frontend

- [x] Log in using Discord SSO
- [x] Can associate your account with an in-game character
    - [ ] Two people cannot associate with one character
    - [ ] If more than one, set one as your 'primary' for use by the bot
    - [ ] Can modify the association after the first time
- [x] Can specify your timezone, all dates should use this timezone
- [x] Anybody can open a new event for signups
    - [x] Specify number of players (ie 5 for M+, 30 for heroic raid, 20 for mythic raid)
    - [x] Specify when it starts and ends
    - [ ] Specify if standbys are allowed
- [ ] Anybody can sign up for an event
    - [ ] Specifies role/roles
    - [ ] Specifies character
    - [ ] Optionally with a message
- [ ] View event details
    - [ ] Includes people signed up
    - [ ] Who signed up and with what roles

#### Bot

- [ ] !character [character-name]
    - [ ] Associates you with the character
    - [ ] Will use your 'primary' from the app by default
    - [ ] Displays your character if no arg supplied
- [ ] !list
    - [ ] Lists the upcoming events with ids
- [ ] !details [id]
    - [ ] Shows details about an event
    - [ ] Number of signups, roles filled (a range because you can specify multiple roles), datetime when it starts and ends


