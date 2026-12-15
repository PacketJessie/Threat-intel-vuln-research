# HTTP in Detail — TryHackMe

Room: https://tryhackme.com/room/httpindetail

## Task 1: What is HTTP(S)?
**Q:** What does HTTP stand for, and what's the difference between HTTP and HTTPS?
**A:** HTTP (HyperText Transfer Protocol) is the protocol browsers and servers use to exchange web content — requests for pages, images, forms, and the responses that come back. HTTPS is the same protocol wrapped in TLS, so traffic is encrypted and the server's identity is verified. Without it, anything sent in plaintext (cookies, credentials, form data) could be read or altered by anyone sitting on the path between client and server.

## Task 2: Requests And Responses
**Q:** Break down the parts of a URL, and the pieces that make up an HTTP request and response.
**A:** A URL is made of the scheme (http/https), host, port, path, query string, and optional fragment — e.g. `https://example.com:443/search?q=http#results`. A request has a method, path, headers, and sometimes a body; a response has a status line, headers, and a body.

## Task 3: HTTP Methods
**Q:** What are the main HTTP methods, and what is each one used for?
**A:** GET retrieves data without side effects. POST submits data that usually changes server state. PUT replaces a resource wholesale. DELETE removes it. The key distinction is idempotency — GET/PUT/DELETE are idempotent, POST generally is not.

## Task 4: HTTP Status Codes
**Q:** What do the five status code ranges mean, and what's a common example of each?
**A:**
- 1xx — informational (100 Continue)
- 2xx — success (200 OK)
- 3xx — redirection (301 Moved Permanently)
- 4xx — client error (404 Not Found)
- 5xx — server error (500 Internal Server Error)

## Task 5: Headers
**Q:** Name a few common request and response headers and what they do.
**A:** Request headers like `Host`, `User-Agent`, and `Cookie` tell the server who's asking and with what context. Response headers like `Set-Cookie`, `Content-Type`, and `Content-Length` tell the client how to handle what's coming back.

## Task 6: Cookies
**Q:** How does a server set a cookie, and how do you inspect one?
**A:** The server sends a `Set-Cookie` header in a response; the browser stores it and attaches it as a `Cookie` header on future requests to the same domain. In browser dev tools, the Application/Storage tab (or the Network tab's request and response headers) shows active cookies along with their flags (`HttpOnly`, `Secure`, `SameSite`) and expiry.

## Task 7: Making Requests
**Q:** Use the room's request emulator to send GET, POST, PUT, and DELETE requests. What did each one return?
**A:** _Fill in from your own session — the emulator's responses depend on its state when you ran it._

## Takeaways
- HTTP is stateless by design; cookies and sessions are the mechanism built on top of it to fake state.
- Status codes and headers carry most of the diagnostic signal in web traffic — this is the same lens Burp Suite surfaces traffic through in the next room.
- This is the foundation for the 5-step exploitation loop: you can't read what traffic does against a target without first knowing what a request and response actually are.
