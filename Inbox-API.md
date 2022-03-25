## URL: /service/authors/{author_id}/inbox

- **GET [local]**: Returns a list of inbox objects sent to the author with author_id (paginated)

  - **Author must be authenticated!**
  - The items are sorted chronologically in which they are sent. 
  - Default _page = 1, size = 15_

Example query with pagination:

- /service/authors/{author_id}/inbox?page=3&size=10

Example request:
```
GET /service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638/inbox HTTP/1.1
Host: <host_name>
Accept: application/json
Accept-Charset: utf-8
``` 

Example response:
```json
{
    "type": "inbox",
    "author": "http://127.0.0.1:5454/service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
    "items":[
        {
            "type": "post",
            "title": "A Friendly post title about a post about web dev",
            "id": "http://127.0.0.1:5454/service/authors/46fbb372-990c-4f4e-9160-880fe0727a80/posts/9c0aa0ce-338b-4bd5-8b15-11359e65f904"
            "source": "http://lastplaceigotthisfrom.com/posts/yyyyy",
            "origin": "http://whereitcamefrom.com/posts/zzzzz",
            "description": "This post discusses stuff -- brief",
            "contentType": "text/plain",
            "content": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:5454/service/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
                "url": "http://127.0.0.1:5454/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
                "host": "http://127.0.0.1:5454/",
                "displayName": "Lara Croft",
                "github": "http://github.com/laracroft",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            "categories": ["web","tutorial"],
            "comments": "http://127.0.0.1:5454/authors/46fbb372-990c-4f4e-9160-880fe0727a80/posts/9c0aa0ce-338b-4bd5-8b15-11359e65f904/comments"
            "published": "2015-03-09T13:07:04+00:00",
            "visibility": "PUBLIC",
            "unlisted": false
        },
        {
            "type": "Follow",
            "summary": "Lara wants to follow Greg",
            "actor": {
                "type": "author",
                "id": "http://127.0.0.1:5454/service/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
                "url": "http://127.0.0.1:5454/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
                "host": "http://127.0.0.1:5454/",
                "displayName": "Lara Croft",
                "github": "http://github.com/laracroft",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            }
            "object": {
                "type": "author",
                "id": "http://127.0.0.1:5454/service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
                "url": "http://127.0.0.1:5454/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
                "host": "http://127.0.0.1:5454/",
                "displayName": "Greg Johnson",
                "github": "http://github.com/gjohnson",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            }
        }
    ]
}
```

What are these fields?
| Field | Type | Description |
| ----- | ---- | ----------- |
| author | url | You get the API object of the author with author_id by sending a GET request to it |
| id | url | You get the API object of the author by sending a GET request to it |
| url | url | You can redirect to it to view the profile page of the author |

Success code:
| Code | Description |
| ---- | ----------- |
| 200 OK | The list of inbox items is returned |

Possible errors:
| Error Code | Description |
| ---------- | ----------- |
| 403 Forbidden | Author is not authenticated |
| 404 Not Found | An author with author_id does not exist, or the page does not exist |

---

- **POST [local, remote]**: Sends an inbox item to the inbox of the author with author_id

  - Valid object types (first letter can be capitalized):
    - _post_
    - _follow_
    - _like_
    - _comment_

Example request:
```
POST /service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638 HTTP/1.1
Host: <host_name>
Authorization: Basic aGVsbG86d29ybGQ=

{
    "type": "Follow",
    "summary": "Lara wants to follow Greg",
    "actor": {
        "type": "author",
        "id": "http://127.0.0.1:5454/service/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
        "url": "http://127.0.0.1:5454/authors/46fbb372-990c-4f4e-9160-880fe0727a80",
        "host": "http://127.0.0.1:5454/",
        "displayName": "Lara Croft",
        "github": "http://github.com/laracroft",
        "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    }
    "object": {
        "type": "author",
        "id": "http://127.0.0.1:5454/service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
        "url": "http://127.0.0.1:5454/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
        "host": "http://127.0.0.1:5454/",
        "displayName": "Greg Johnson",
        "github": "http://github.com/gjohnson",
        "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    }
}
```

There is no return object.

Success code:
| Code | Description |
| ---- | ----------- |
| 201 Created | The object is sent to the inbox |

Possible errors:
| Error Code | Description |
| ---------- | ----------- |
| 400 Bad Request | Invalid object type, or missing fields |
| 401 Unauthorized | Invalid server node username and password |
| 404 Not Found | An author with author_id does not exist |

--- 

- **DELETE [local]**: Clears the inbox

Example request:
```
DELETE /service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638/inbox HTTP/1.1
Host: <host_name>
```

There is no return object.

Success code:
| Code | Description |
| ---- | ----------- |
| 204 No Content | The inbox is cleared |

Possible errors:
| Error Code | Description |
| ---------- | ----------- |
| 404 Not Found | An author with author_id does not exist |
