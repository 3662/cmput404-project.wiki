## URL: /service/authors/{author_id}/posts/{post_id}/likes/comments{comment_id}/likes

- **GET [local, remote]**: Returns a list of likes from other authors on the comment with comment_id on the post with post_id written by the author with author_id.

Example request:
```
GET /service/authors/46fbb372-990c-4f4e-9160-880fe0727a80/posts/9c0aa0ce-338b-4bd5-8b15-11359e65f904/comments/e280d24d-53c1-4c12-9f46-b710f68f900b HTTP/1.1
Host: <host_name>
Authorization: Basic aGVsbG86d29ybGQ=
Accept: application/json
Accept-Charset: utf-8
``` 

Example response:
```json
{
    "type": "liked",
    "items": [
        {
            "@context": "https://www.w3.org/ns/activitystreams",
            "summary": "Greg Johnson Likes your comment",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:5454/service/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
                "url": "http://127.0.0.1:5454/authors/bfc69dea-fa71-4ac4-9fba-59a77d8cd638",
                "host": "http://127.0.0.1:5454/",
                "displayName": "Greg Johnson",
                "github": "http://github.com/gjohnson",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            "object": "http://127.0.0.1:5454/service/authors/46fbb372-990c-4f4e-9160-880fe0727a80/posts/9c0aa0ce-338b-4bd5-8b15-11359e65f904/comments/e280d24d-53c1-4c12-9f46-b710f68f900b"
        },
    ]
}
```

Success code:
| Code | Description |
| ---- | ----------- |
| 200 OK | The list of Likes API object is returned |

Possible errors:
| Error Code | Description |
| ---------- | ----------- |
| 401 Unauthorized | Invalid server node username and password |
| 404 Not Found | An author with author_id, a post with post_id, or a comment with comment_id does not exist |

