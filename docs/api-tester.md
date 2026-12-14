# API Tester

https://www.devconsole.org/api-testing

Send REST and GraphQL requests, check the responses and keep the requests you use often.

## Send your first request

1. Choose the method and enter the URL.
2. Add query parameters, headers or cookies as needed.
3. For POST, PUT and PATCH, choose a body type: raw (JSON, XML, text, HTML, JavaScript), form-data, URL-encoded or a binary file.
4. Send. The response shows the status, time, headers and body.

## Authentication

| Type | What you enter |
|---|---|
| Bearer Token | The token |
| Basic Auth | Username and password |
| API Key | Name and value, sent as a header or a query parameter |

## Environment variables

Define variables once and use them as `{{NAME}}` in the URL, headers, body and authentication fields. A typical setup is `{{BASE_URL}}` and `{{TOKEN}}`, switched between environments instead of editing every request.

## Tests

Add checks that run on each response: status code, response time, body contents, a header value or a JSON field.

## Performance mode

Sends the same request many times, with the number of requests and concurrency you choose, and reports status and time for each. Only run it against services you own or are allowed to load test.

## Saving, importing and sharing

- Save requests into collections (folders). They are stored in your browser.
- **Import** a Postman collection, a cURL command or an OpenAPI specification.
- **Export** as a Postman collection.
- **Share** creates a link containing the request. Check it for tokens and passwords before sending it to anyone.
- **Code snippets** in JavaScript, Node.js, Python, cURL, PHP, Java, Go, C# and Ruby.

## The CORS proxy

Browsers block many cross-origin API calls. To get around that, requests go through DevConsole's proxy, which is **on by default**. That means your request, including any credentials in it, passes through DevConsole's server.

Turn the proxy off to send requests directly from your browser. You need to do that for APIs on your own machine or private network, which the proxy refuses to reach, and the API must then allow cross-origin requests.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| Network error with the proxy off | The API doesn't send CORS headers for this site. Turn the proxy on, or allow the origin on your server |
| "Private URLs are not allowed" | The proxy won't call localhost or private addresses. Turn it off |
| 401 or 403 | Check the authentication type and that variables such as `{{TOKEN}}` are defined |
