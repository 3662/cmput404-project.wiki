URL: /service/authors

- **GET [local, remote]**: Retrieves all author profiles in the server (paginated)

    - Default _page = 1, size = 15_

Example query with pagination:

- /service/authors?page=3&size=10

Example request:

```
GET /service/authors HTTP/1.1
Host: <host_name>
Authorization: Basic aGVsbG86d29ybGQ=
Accept: application/json
Accept-Charset: utf-8
``` 

Example response:
```
```
Possible errors:

| Error Code | Description |
| ---------- | ----------- |
| 401 Unauthorized | Invalid server node username and password |
| 404 Not Found | An author with author_id does not exist |
