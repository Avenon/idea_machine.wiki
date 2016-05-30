## Versioning 
Generally it's a good idea to keep several versions of API at the same time (external API consumers, such as mobile clients couldn't be updated as fast as a server). There are several approaches to achieve that. One of them, probably not the best one, but viable is using versioned URLs like `/api/v1/`.

Other option is use some kind of headers to send version: either in modified `Accept` header, either in custom header `Api-Version`.

Additional info:

- http://www.baeldung.com/rest-versioning
- https://blog.pivotal.io/labs/labs/api-versioning

## Required methods
### User management
### Session management
### Ideas
### Tags
