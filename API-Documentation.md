`Base URL`: `/api/v1`

## `/search`

The `/search` endpoint lets you search for media content (movies, series, anime, etc.) across all enabled and configured sources in your AIOStreams instance.

---

### Query Parameters

| Name  | Type   | Required | Description                                   | Example            |
|-------|--------|----------|-----------------------------------------------|--------------------|
| type  | string | Yes      | Type of content to search for. Supported values include: `movie`, `series`, `anime`, etc. | `movie`            |
| id    | string | Yes      | ID of the media (TMDb, IMDb, or other supported identifier). | `tt1234567`, `tmdb:2131` |

---

### Authentication

You must authenticate your request by **one** of the following methods:

#### 1. Basic Authentication

- Use the `Authorization` header with the `Basic` scheme.
- Username: your user UUID
- Password: your user password
- Example:
    ```
    Authorization: Basic <base64(uuid:password)>
    ```

---

### Unauthenticated Requests

Alternatively, you can provide the `x-aiostreams-user-data` header.  
> [!NOTE]
> This method allows unauthenticated requests and may be disabled. Check the [status](#-status) endpoint's `allowUnauthenticatedSearchApiRequests`.

- Add the header `x-aiostreams-user-data` with a **base64-encoded UserData object**.
- UserData can be exported from the config page.
- [See the UserData schema here.](#) <!-- Replace with actual schema link -->

---

### Response

Returns a JSON object with the following structure:

```json
{
  "success": true,
  "detail": "Optional detail message",
  "error": null,
  "data": {
    "results": [
      /* Array of SearchResult objects */
    ],
    "errors": [
      {
        "title": "Error title",
        "description": "Detailed description of the error"
      }
    ]
  }
}
```

#### Top-level Properties

| Name    | Type                | Description                                                |
|---------|---------------------|------------------------------------------------------------|
| success | boolean             | `true` if the search was successful, otherwise `false`     |
| detail  | string \| null      | Optional detail message                                    |
| error   | object \| null      | Error object if the request failed                         |
| data    | object \| null      | Data object containing results and any per-source errors   |

##### Error Object

| Name    | Type   | Description                                      |
|---------|--------|--------------------------------------------------|
| code    | string | Machine-readable error code                      |
| message | string | Human-readable error message                     |

##### Data Object

| Name    | Type                | Description                                |
|---------|---------------------|--------------------------------------------|
| results | SearchResult[]      | Array of search results ([see schema](#))  |
| errors  | object[]            | List of errors that occurred during search |

---

### Example Request

```http
GET /api/v1/search?type=movie&id=tt1234567 HTTP/1.1
Authorization: Basic bXktdXVpZDpteS1wYXNzd29yZA==
```

or

```http
GET /api/v1/search?type=series&id=tmdb:2131 HTTP/1.1
x-aiostreams-user-data: eyJ1c2VySWQiOiAiYWJjZCIsICJwYXNzd29yZCI6ICJzZWNyZXQifQ==
```

---

### Example Response

```json
{
  "success": true,
  "detail": null,
  "error": null,
  "data": {
    "results": [
      {
        /* SearchResult object; [see schema](#) */
      }
    ],
    "errors": []
  }
}
```

If an error occurs:

```json
{
  "success": false,
  "detail": null,
  "error": {
    "code": "BAD_REQUEST",
    "message": "Invalid credentials"
  },
  "data": null
}
```

---

### Schemas

- [UserData schema](#)
- [SearchResult schema](#)

---