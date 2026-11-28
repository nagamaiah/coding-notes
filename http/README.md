# HTTP

HTTP methods, status codes, headers, and request/response basics.

## Quick reference
- Use methods according to their safe/idempotent semantics.
- HTTPS protects transport but does not replace authorization.

## Notes

Methods: `GET`/`HEAD` read, `POST` submits, `PUT` replaces, `PATCH` partially updates, and `DELETE` removes. Status classes: `2xx` success, `3xx` redirect, `4xx` request/client issue, `5xx` server issue. Messages contain a start line, headers, a blank line, and an optional body.

## Documentation
- [https://www.rfc-editor.org/rfc/rfc9110](https://www.rfc-editor.org/rfc/rfc9110)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

Http

-- HTTP messages are how data is exchanged between a server and a client. There are two types of messages: Requests sent by the client to trigger
   an action on the server, and Responses, the answer from the server.

-- HTTP requests are messages sent by the client to initiate an action on the server.

-- Two types of HTTP protocol versions
	1. HTTP/1.1
	2. HTTP/2

-- HTTP request/response contains
	1. Start-line/Status-line
	2. HTTP Header
	3. Empty Line
	4. Http Body
