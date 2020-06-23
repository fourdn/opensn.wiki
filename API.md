## Table of contents
1. [Authentication API](#authentication)
    1. [Authenticating](#authenticating)
2. [Registration API](#registration)
    1. [Registering](#registering)
3. [Publication API](#publication)
    1. [Creating a new post on the target's wall](#creating_new_post)
    2. [Getting the post by id](#getting_the_post)
    3. [Updating the post by id](#updating_the_post)
    4. [Deleting the post by id](#deleting_the_post)

***

## Authentication API <a name="authentication"></a>

### Authenticating: <a name="authenticating"></a>
```http
POST /login

username=string&password=string
```
**Responses:**

| Http code | Description |
|-----------|-------------|
|    200    | Successful login |
|    403    | Bad credentials |
|    401    | Access a resource, but is not authenticated |

***

## Registration API <a name="registration"></a>

### Registering: <a name="registering"></a>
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

## Publication API <a name="publication"></a>

### Creating a new post on the target's wall: <a name="creating_new_post"></a>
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

### Getting the post by id: <a name="getting_the_post"></a>
```http
GET /publication/{id}
```

**Possible responses:**

| Http code | Description |
|-----------|-------------|
|    200    | OK |
|    403    | User does not have read permission |
|    404    | Publication with such id does not exist |

Only when `Http code` is `200`:
```json
{
  "publicationId": "int",
  "authorId": "string",
  "contentType": "string",
  "content": "string"
}
```

### Updating the post by id: <a name="updating_the_post"></a>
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
|    404    | Publication with such id does not exist |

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

### Deleting the post by id: <a name="deleting_the_post"></a>
```http
DELETE /publication/{id}
```

**Possible responses:**

| Http code | Description |
|-----------|-------------|
|    200    | Publication deleted |
|    403    | User does not have permission to delete the publication |
|    404    | Publication with such id does not exist |

