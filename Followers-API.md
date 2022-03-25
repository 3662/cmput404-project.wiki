## URL: /service/authors/{author_id}/followers

- **GET [local, remote]**: Returns a list of authors following the author with author_id.

Example request:
```
GET /service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638/followers HTTP/1.1
Host: <host_name>
Authorization: Basic aGVsbG86d29ybGQ=
Accept: application/json
Accept-Charset: utf-8
``` 

Example response:
```json
{
    "type": "followers",      
    "items":[
        {
            "type": "author",
            "id": "http://127.0.0.1:5454/service/authors/8e7209b2-5682-4b18-8908-4b1ef1bd3365",
            "url": "http://127.0.0.1:5454/authors/8e7209b2-5682-4b18-8908-4b1ef1bd3365",
            "host": "http://127.0.0.1:5454/",
            "displayName": "Jejoon Ryu",
            "github": "http://github.com/rjejoon",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:5454/service/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
            "host": "http://127.0.0.1:5454/",
            "displayName": "Lara Croft",
            "url": "http://127.0.0.1:5454/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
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
| 200 OK | The list of follower author API objects is returned |

Possible errors:
| Error Code | Description |
| ---------- | ----------- |
| 401 Unauthorized | Invalid server node username and password |
| 404 Not Found | An author with author_id does not exist |