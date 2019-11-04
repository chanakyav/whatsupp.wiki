# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information for profile and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `contacts`
* `GET /api/contacts` - returns relevant contacts (filtered by data/params)
* `POST /api/contacts` - creates a contact 
* `DELETE /api/contacts/` - removes a contact (deletes by pair: user_id & contact_id)

### `chats`
* `GET /api/chats/` - returns relevant chats
* `GET /api/chat/:id` - returns a chat's info 
* `POST /api/chats/` - creates a chat
* `PATCH /api/chats/:id` - edit a chat (add/remove users)
* `DELETE /api/chats/:id` - remove chat

### `messages`
* `GET /api/chats/:id/messages` - returns messages that belong to a chat
* `POST /api/chats/:id/message` - adds a message to a chat 
