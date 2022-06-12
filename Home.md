# API Endpoint Summary

| End Point | GET | POST | PUT | DELETE |
|-------|---|---|---|---|
| api/post  | ✔️ | ✔️ | ❌ | ❌ |
| api/post/:id  | ✔️ | ❌ | ✔️ | ✔️ |
| api/reply/:replyId  | ❌ | ❌ | ❌ | ✔️ |
| api/reply/:postId  | ✔️ | ✔️ | ❌ | ❌ |
| api/reply/:postId/:replyId  | ❌ | ❌ | ✔️ | ❌ |

# DB Schema

| Post |
|-------|
| id |
| title |
| content |
| pictureId |
| reply_id |
| like_id |

| Picture |
|-------|
| id |
| originalFileName |
| fileName |
| filePath |

| Likes |
|-------|
| id |
| userId |

| Reply |
|-------|
| id |
| reply |