## URL: /service/authors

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
```json
{
    "type": "authors",
    "count": 2,
    "items":[
        {
            "type": "author",
            "id": "http://127.0.0.1:5454/service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
            "url": "http://127.0.0.1:5454/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
            "host": "http://127.0.0.1:5454/",
            "displayName": "Greg Johnson",
            "github": "http://github.com/gjohnson",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:5454/service/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
            "url": "http://127.0.0.1:5454/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
            "host": "http://127.0.0.1:5454/",
            "displayName": "Lara Croft",
            "github": "http://github.com/laracroft",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        }
    ]
}    
```
What are _id_ and _url_ fields?
| Field | Type | Description |
| ----- | ---- | ----------- |
| id | url | You get the API object of the author by sending a GET request to it |
| url | url | You can redirect to it to view the profile page of the author |

Success code:
| Code | Description |
| ---- | ----------- |
| 200 OK | The list of author API objects is updated |

Possible errors:

| Error Code | Description |
| ---------- | ----------- |
| 401 Unauthorized | Invalid server node username and password |
| 404 Not Found | An author with author_id does not exist, or the page does not exist|