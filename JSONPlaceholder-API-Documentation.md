# JSONPlaceholder API Documentation

## Overview

JSONPlaceholder is a free, publicly accessible mock REST API used for testing and practicing API requests.

This documentation explains how to retrieve posts using the JSONPlaceholder API. It covers the base URL, endpoints, HTTP methods, request examples, JSON responses, and basic troubleshooting.

## Base URL and Endpoints

The JSONPlaceholder API uses the following base URL:

`https://jsonplaceholder.typicode.com`

The `/posts` endpoint provides access to post resources. To retrieve a specific post, add its unique ID to the end of the endpoint.

For example, `/posts/1` retrieves post number 1.

The complete request URL is:

`https://jsonplaceholder.typicode.com/posts/1`

## HTTP Method

The JSONPlaceholder API uses the `GET` method to retrieve post information. A GET request allows users to access data without creating, updating, or deleting resources.

## Request Example

To retrieve a specific post, send a GET request to the following URL:

```http
GET https://jsonplaceholder.typicode.com/posts/1
```

## Expected Response

When a GET request is successful, the API returns a JSON object containing the requested post's information.

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum"
}
```

The response contains the following fields:

- `userId` – Identifies the user who created the post.
- `id` – Identifies the post.
- `title` – Contains the title of the post.
- `body` – Contains the content of the post.

## Response Status Codes

The API uses HTTP status codes to indicate whether a request was successful or encountered a problem.

- `200 OK` – The request was successful, and the requested post was returned.
- Empty JSON object (`{}`) – Returned when the requested post ID does not exist.

For example, requesting a post with an ID that does not exist:

```http
GET https://jsonplaceholder.typicode.com/posts/9999
```

The API returns an empty JSON object:

{}

This example demonstrates what the API returns when a requested post ID does not exist.

## Troubleshooting

### 1. The API does not return the expected post

**Possible cause:** The post ID in the request URL may be incorrect or may not exist.

**What to check:**

- Make sure the URL follows this format:
  `https://jsonplaceholder.typicode.com/posts/1`
- Check that the post ID is correct.
- Try opening a known post, such as `https://jsonplaceholder.typicode.com/posts/1`

### 2. The API returns an error or does not load

**Possible cause:** The API URL may be incorrect, or the internet connection may be unavailable.

**What to check:**

- Make sure the base URL is spelled correctly.
- Check that your device is connected to the internet.
- Try opening the API's base URL in a browser:
  `https://jsonplaceholder.typicode.com`

If the base URL does not load, check your internet connection and try again.

## Conclusion

This documentation demonstrated how to retrieve a specific post using the JSONPlaceholder API. It covered the base URL, endpoints, GET requests, JSON responses, response status codes, and basic troubleshooting. By following these examples, users can better understand how to make simple API requests and interpret the information returned.

## Full Documentation

For detailed API instructions, examples, and responses, view the complete PDF guide below.

[View JSONPlaceholder API Documentation (PDF)](JSONPlaceholder-API-Documentation.pdf)

