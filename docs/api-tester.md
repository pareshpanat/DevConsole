# API Studio

https://www.devconsole.org/api-testing

Send REST and GraphQL requests, check the responses and keep the requests you use often. API Studio was called API Tester until December 2026. Its address is still `/api-testing`, so old links and shared requests keep working.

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

- Save requests into collections, and pick a folder for each one when you save it. They are stored in your browser.
- On your first visit, a **Test collection** folder is there with Test GET, Test POST, Test PUT and Test DELETE requests to a free test API, so you can try API Studio right away. Delete it whenever you like, and it won't come back.
- The collections panel on the left works like the Coder AI chat list: search it, open a request with a click, and move it to another folder or delete it from its menu.
- **Import** a Postman collection, a cURL command or an OpenAPI specification. A Postman collection keeps its folders and its variables. An import adds to what you have and never removes anything.
- **Export** saves your collections as a Postman v2.1 collection that Postman can open. Variables stay as `{{NAME}}`, so their values aren't written into the file.
- Environments can be exported and imported too, as Postman environment files.
- **Full screen**, in the bar at the top of API Studio, gives it the whole window. Press Esc to leave it. If a menu or dialog is open, Esc closes that first.
- **Share** creates a link containing the request. Check it for tokens and passwords before sending it to anyone.
- **Code snippets** in JavaScript, Node.js, Python, cURL, PHP, Java, Go, C# and Ruby.

## The CORS proxy

Browsers block many cross-origin API calls. To get around that, requests go through DevConsole's proxy, which is **on by default**. That means your request, including any credentials in it, passes through DevConsole's server.

The proxy only reaches public internet addresses. It checks the address before sending, and checks every redirect again, so a public address that redirects to a private one is refused. Requests through it can be up to 10 MB each way, wait up to 30 seconds and follow up to 10 redirects. It may also run a quick Cloudflare Turnstile person check, often with nothing to click, to stop scripts misusing it; if a request asks for one, send it again.

Requests to `localhost` and other private addresses always go straight from your browser, even with the proxy on. Turn the proxy off to send any other request straight from your browser too. Either way, the API must then allow cross-origin requests from https://www.devconsole.org.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| Network error with the proxy off | The API doesn't send CORS headers for this site. Turn the proxy on, or allow the origin on your server |
| "… points to a private address" or "… redirects to …, which is a private address" | The proxy only reaches public addresses, including after a redirect. Use the private address itself, which goes straight from your browser |
| "The request proxy needs a quick person check" | Send the request again so the check can run |
| 401 or 403 | Check the authentication type and that variables such as `{{TOKEN}}` are defined |
