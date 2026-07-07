# HTTP Methods and Status Codes Exploration

## Objective

This project demonstrates the use of HTTP methods (GET, POST, PUT, and DELETE) using the JSONPlaceholder public API. Each request includes the method, URL, request body (if applicable), response status code, and an explanation of the returned status code.

---

## Tools Used

- cURL
- Windows Command Prompt
- JSONPlaceholder API

Base URL:

https://jsonplaceholder.typicode.com

---

## GET Request

### Command

```bash
curl -i https://jsonplaceholder.typicode.com/posts/1
```

### URL

https://jsonplaceholder.typicode.com/posts/1

### Request Body

None

### Status Code

200 OK

### Explanation

The request was successful, and the server returned the requested resource.

---

## POST Request

### Command

```bash
curl -i -X POST https://jsonplaceholder.typicode.com/posts -H "Content-Type: application/json" -d "{\"title\":\"Test\",\"body\":\"Demo\",\"userId\":1}"
```

### URL

https://jsonplaceholder.typicode.com/posts

### Request Body

```json
{
  "title": "Test",
  "body": "Demo",
  "userId": 1
}
```

### Status Code

201 Created

### Explanation

The request successfully created a new resource on the server.

---

## PUT Request

### Command

```bash
curl -i -X PUT https://jsonplaceholder.typicode.com/posts/1 -H "Content-Type: application/json" -d "{\"id\":1,\"title\":\"Updated\",\"body\":\"Updated Content\",\"userId\":1}"
```

### URL

https://jsonplaceholder.typicode.com/posts/1

### Request Body

```json
{
  "id": 1,
  "title": "Updated",
  "body": "Updated Content",
  "userId": 1
}
```

### Status Code

200 OK

### Explanation

The existing resource was successfully updated.

---

## DELETE Request

### Command

```bash
curl -i -X DELETE https://jsonplaceholder.typicode.com/posts/1
```

### URL

https://jsonplaceholder.typicode.com/posts/1

### Request Body

None

### Status Code

200 OK

### Explanation

The server successfully processed the delete request. JSONPlaceholder simulates deletion and returns a successful response.

---

## Error Testing

### 404 Not Found

#### Command

```bash
curl -i https://jsonplaceholder.typicode.com/invalidendpoint
```

#### Status Code

404 Not Found

#### Explanation

The requested endpoint does not exist on the server, so the server returned a 404 error.

---

## Idempotent Methods

Idempotent methods produce the same result when executed multiple times.

### Idempotent

- GET
- PUT
- DELETE

### Non-Idempotent

- POST

### Why It Matters

Idempotent methods can be retried safely without causing unintended changes to server data. This improves reliability when network failures occur.

---

## Screenshots

The repository contains screenshots demonstrating all requests and responses:

- get-request.png
- post-request.png
- put-request.png
- delete-request.png
- error-tests.png

---

## Conclusion

This project successfully demonstrated:

- GET request (200 OK)
- POST request (201 Created)
- PUT request (200 OK)
- DELETE request (200 OK)
- 404 Not Found error
- Identification of idempotent and non-idempotent methods
- Explanation of HTTP status codes
