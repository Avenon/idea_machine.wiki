## Versioning 
Generally it's a good idea to keep several versions of API at the same time (external API consumers, such as mobile clients couldn't be updated as fast as a server). There are several approaches to achieve that. One of them, probably not the best one, but viable is using versioned URLs like `/api/v1/`.

Other option is use some kind of headers to send version: either in modified `Accept` header, either in custom header `Api-Version`.

Additional info:

- http://www.baeldung.com/rest-versioning
- https://blog.pivotal.io/labs/labs/api-versioning

## Required methods
### User management

- `POST /api/users/` Create new user with email/password
- `PUT /api/users/` Update current user
- `GET /api/users/current` Update current user

- *(optional)*  `GET /api/users/` Get list of users, params: limit/after

### Session management
**TODO: discuss**
### Ideas

- `POST /api/ideas/` Create new idea for current user, params:
  - text
  - tags[array]
- `GET /api/ideas/` Get list of users, params:
  - limit
  - after
  - *(optional)* tags[array]
- `PUT /api/ideas/:id` Update an idea
- `DELETE /api/ideas/:id` Delete an idea

### Tags
- `GET /api/tags/` Get list of tags for current user, params:
  - limit
  - after
- `DELETE /api/ideas/:tag` Delete an idea