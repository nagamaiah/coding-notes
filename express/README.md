# Express.js

Build Node.js HTTP APIs with routing and middleware.

## Quick reference
- Keep routes, middleware, and error handling modular.
- Validate request data and configure proxy/security behavior deliberately.

## Notes

```js
import express from 'express';
const app = express();
app.use(express.json());
app.get('/health', (_req, res) => res.json({ ok: true }));
app.post('/items', (req, res) => {
  // Validate req.body before using it.
  res.status(201).json({ item: req.body });
});
app.listen(process.env.PORT ?? 3000);
```

Use a final error-handling middleware, return safe client errors, and keep internal stack traces in server logs only.

## Documentation
- [https://expressjs.com/](https://expressjs.com/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

Express.js is a lightweight web framework for Node.js. It provides tools for building web servers and APIs

### Uses :
Defines routes such as GET, POST, PUT, and DELETE. Support restfull api methods
Reads request bodies, URL parameters, query parameters, and headers
Provides middleware such as JSON parsing, CORS, authentication, and logging
Helps organize APIs with express.Router()
Sends JSON responses easily
Handles errors centrally
Works well with databases such as MongoDB, PostgreSQL, and MySQL

### Express is commonly used to build:
REST APIs
Backend services for web applications
Mobile application backends
Authentication systems
CRUD applications
E-commerce APIs
Admin dashboards
Microservices
Server-side rendered websites
File upload and image-processing APIs


### Create a server in nodejs
import http from 'http';

http.createServer((req, res) => {
  res.end('Hello');
}).listen(5000);

### Create a server in expressjs
import express from 'express';

const app = express();
app.get('/', (req, res) => {
  res.send('Hello');
});

app.listen(5000);


Recom Folder Structure
routes/
controllers/
services/
models/
middleware/
validators/
