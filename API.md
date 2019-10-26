## Login API

### To login:
```http
POST /login

login=string&password=string
```
**Responses:**

| Http code | Description |
|---|---|
| 200 | Successful login |
| 403 | Bad credentials |
| 401 | Access a resource, but is not authenticated |

## Register API

### To register:
```http
POST /registration

{
  "username": "string",
  "password": "string"
}
```

**Possible responses:**
```json
{
  "success": "boolean",
  "message": "string",
  "statusCode": "int"
}
```

| statusCode | message | success |
|---|---|---|
| 0 | "You've been successfully registered" | true |
| 1 | "Username is already taken" | false |
| 2 | "Username's length can't be less than 3" | false |
| 3 | "Password's length can't be less than 3" | false |

## Publication API

### To create a new post on your wall:
```http
POST /publication

{
  "targetId": "string",
  "authorId": "string",
  "privateStatus": "string",
  "contentType": "string",
  "content": "string"
}
```
Where `contentType` can be one from the list:
- text
- image
- audio
When `content` is not "text", it will contain a link to the media.

`privateStatus` defines a group of users that can view the publication:
- PRIVATE
- FRIENDS
- PUBLIC

**Possible responses:**

| Http code | Description |
|---|---|
| 201 | Publication created |
| 400 | One (or more) of the fields has an irregular value |
| 403 | Permission denied |

```json
{
  "success": "boolean",
  "errorMessages": {
    "targetId": "string",
    "authorId": "string",
    "privateStatus": "string",
    "contentType": "string",
    "content": "string"
  }
}
```
The `errorMessages` contains an error message for the request fields, otherwise - `null`.

### To get the post by id:
```http
GET /publication/{id}
```

**Possible responses:**
`TODO`
