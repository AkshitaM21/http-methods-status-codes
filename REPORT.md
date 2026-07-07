# HTTP Methods and Status Codes Report

## GET Request

| Field | Value |
|---------|---------|
| Method | GET |
| URL | https://jsonplaceholder.typicode.com/posts/1 |
| Request Body | None |
| Status Code | 200 OK |

### Explanation

The server successfully processed the request and returned the requested resource.

---

## POST Request

| Field | Value |
|---------|---------|
| Method | POST |
| URL | https://jsonplaceholder.typicode.com/posts |
| Request Body | {"title":"Test","body":"Demo","userId":1} |
| Status Code | 201 Created |

### Explanation

A new resource was successfully created by the server.

---

## PUT Request

| Field | Value |
|---------|---------|
| Method | PUT |
| URL | https://jsonplaceholder.typicode.com/posts/1 |
| Request Body | {"id":1,"title":"Updated","body":"Updated Content","userId":1} |
| Status Code | 200 OK |

### Explanation

The resource was successfully updated.

---

## DELETE Request

| Field | Value |
|---------|---------|
| Method | DELETE |
| URL | https://jsonplaceholder.typicode.com/posts/1 |
| Request Body | None |
| Status Code | 200 OK |

### Explanation

The server successfully processed the delete request. JSONPlaceholder simulates deletion and returns a successful response.

---

## Error Testing

### 404 Not Found

| Field | Value |
|---------|---------|
| URL | https://jsonplaceholder.typicode.com/invalidendpoint |
| Status Code | 404 Not Found |

### Explanation

The endpoint does not exist on the server, so the request returned a 404 error.

---

## Idempotent Methods

### Idempotent Methods

- GET
- PUT
- DELETE

### Non-Idempotent Method

- POST

### Why Idempotency Matters

An idempotent request can be executed multiple times without changing the final state of the resource. This makes systems more reliable because requests can be safely retried if network issues occur.

---

## Summary

This exercise demonstrated the behavior of common HTTP methods and their associated status codes using a public REST API. The results showed successful GET, POST, PUT, and DELETE operations, as well as a 404 error response. The project also highlighted the importance of idempotent methods in web communication.
