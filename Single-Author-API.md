## URL: /service/authors/{author_id}

- **GET [local, remote]**: Returns the detail of an author with author_id.

Example request:
```
GET /service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638 HTTP/1.1
Host: <host_name>
Authorization: Basic aGVsbG86d29ybGQ=
Accept: application/json
Accept-Charset: utf-8
``` 

Example response:
```json
{
    "type": "author",
    "id": "http://127.0.0.1:5454/service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
    "url": "http://127.0.0.1:5454/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
    "host": "http://127.0.0.1:5454/",
    "displayName": "Greg Johnson",
    "github": "http://github.com/gjohnson",
    "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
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
| 200 OK | The author API object is returned |

Possible errors:
| Error Code | Description |
| ---------- | ----------- |
| 401 Unauthorized | Invalid server node username and password |
| 404 Not Found | An author with author_id does not exist |

---

- **POST [local]**: Updates the profile of author with author_id

  - **Author must be authenticated!**

Example request
```
POST /service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638 HTTP/1.1
Host: <host_name>

{
    "type": "author",
    "id": "http://127.0.0.1:5454/service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
    "url": "http://127.0.0.1:5454/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
    "host": "http://127.0.0.1:5454/",
    "displayName": "Greg Johnson",
    "github": "http://github.com/gjohnson",
    "profileImage": "https://different-image.com"
}
``` 

There is no return object.

What are _id_ and _url_ fields?
| Field | Type | Description |
| ----- | ---- | ----------- |
| id | url | You get the API object of the author by sending a GET request to it |
| url | url | You can redirect to it to view the profile page of the author |

Success code:
| Code | Description |
| ---- | ----------- |
| 200 OK | The author profile is updated |
 
Possible errors:
| Error Code | Description |
| ---------- | ----------- |
| 400 Bad Request | Form data is invalid |
| 403 Forbidden | Author is not authenticated |
| 404 Not Found | An author with author_id does not exist |

