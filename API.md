## Authentication API

### Authenticating:
```http
POST /login

login=string&password=string
```
**Responses:**

| Http code | Description |
|-----------|-------------|
|    200    | Successful login |
|    403    | Bad credentials |
|    401    | Access a resource, but is not authenticated |

***

## Registration API

### Registering:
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
|------------|---------|---------|
|     0      | "You've been successfully registered"    | true  |
|     1      | "Username is already taken"              | false |
|     2      | "Username's length can't be less than 3" | false |
|     3      | "Password's length can't be less than 3" | false |

***

## Publication API

### Creating a new post on your wall:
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
Where the `contentType` can be one from the list:
- text
- image
- audio

When the `content` is not "text", it will contain a link to the media.

The `privateStatus` defines a group of users that can view the publication:
- PRIVATE
- FRIENDS
- PUBLIC

**Possible responses:**

| Http code | Description |
|-----------|-------------|
|    201    | Publication created |
|    400    | One (or more) of the fields has an irregular value |
|    403    | Permission denied |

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
The `errorMessages` contains error messages for the request fields, otherwise - `null`.

### Getting the post by id:
```http
GET /publication/{id}
```

**Possible responses:**

| Http code | Description |
|-----------|-------------|
|    200    | OK |
|    403    | User does not have read permission |

Only when `Http code` is `200`:
```json
{
  "publicationId": "int",
  "authorId": "string",
  "contentType": "string",
  "content": "string"
}
```

### Updating the post by id:
```http
PATCH /publication/{id}

{
  "contentType": "string",
  "content": "string"
}
```

**Possible responses:**

| Http code | Description |
|-----------|-------------|
|    200    | Publication updated |
|    400    | One (or more) of the fields has an irregular value |
|    403    | User does not have permission to update the publication |

```json
{
  "success": "boolean",
  "errorMessages": {
    "contentType": "string",
    "content": "string"
  }
}
```

The `errorMessages` contains error messages for the request fields, otherwise - `null`.

### Deleting the post by id
```http
DELETE /publication/{id}
```

**Possible responses:**

| Http code | Description |
|-----------|-------------|
|    200    | Publication deleted |
|    403    | User does not have permission to delete the publication |
