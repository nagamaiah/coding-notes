# Node.js

Build JavaScript services and scripts on the Node.js runtime.

## Quick reference
- Use an actively supported LTS version in production.
- Handle rejected promises and shutdown signals explicitly.
- Use `npm ci` for repeatable CI installs.

## Notes

```sh
node --version
npm init -y
npm install express
npm install --save-dev eslint
npm ci
npm test
```

Commit the lockfile. Avoid blocking the event loop with long synchronous work, validate environment variables at startup, and keep secrets outside source control.

## Documentation
- [https://nodejs.org/docs/latest/api/](https://nodejs.org/docs/latest/api/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

### What is nodejs
1. Node.js is an open-source, server-side runtime environment that allows you to run JavaScript code on the server.
2. It uses the V8 JavaScript engine
3. Node.js enables developers to build web applications using JavaScript both on the client-side and the server-side.
4. Asynchronous and Non-blocking: Node.js is built on an event-driven, non-blocking I/O model.
5. Node.js has a rich ecosystem of packages and libraries available through the npm (Node Package Manager) registry.
6. JavaScript is the language. Node.js is an environment that lets JavaScript run outside the browser.

Normal JS : JavaScript -> Chrome / Firefox / Edge -> Browser JavaScript Engine
Node JS : JavaScript -> Node.js -> Operating System / Server

NPM : Node Package Manger
NPX : Node Package Execute

// npm vs npx
-- npm is used to download JavaScript packages from Node Package Manager, and npx is used to execute JavaScript packages downloaded this way.
-- NPM is a package manager used to install, delete, and update Javascript packages on your machine.
-- NPX is a package executer, and it is used to execute javascript packages directly, without installing them.

### Node.js lets JavaScript interact with things like:
Files
Databases
HTTP requests
Operating system
Network
Servers
Command line
APIs

### Node.js uses the V8 JavaScript engine from Google Chrome

### Why we use nodejs
Build backend servers. You can create an HTTP server
Build REST APIs. Node.js is commonly used for APIs and backend applications.
Work with databases
Build command-line tools. You can create programs that run from the terminal.

### Node.js uses an event-driven, non-blocking I/O model.

### npm commands
### NPM is a package manager for Node.js and is used mainly to:
Install JavaScript/Node.js packages/modules
Manage project dependencies
Run project scripts
Share/publish JavaScript packages

1. npm init
Creates a new package.json file for your project.
package.json stores information about your project and its dependencies.
npm init -y  : -y means accept all default answers. quickly creates package.json.


2. npm install
reads your package.json and installs the dependencies.
npm downloads those packages into: node_modules/
It also creates/updates: package-lock.json

3. npm install module
This installs a new package into your project
npm install express : Downloads express -> Puts it in node_modules -> Adds it to package.json -> Updates package-lock.json
npm install -D vite  or  npm install vite--save-dev :  It installs the package as a development dependency.

4. npm run dev
Create a development server and give url to browse
package.json -> "dev": "vite" -> Vite starts -> Development server

5. npm run build
This creates a production build of your application in dist/ folder

6. npm run
npm run executes scripts defined inside package.json

7. npm uninstall
Remove a package : npm uninstall axios (removes: node_modules/axios)

8. npm update
Updates packages according to the version ranges specified in package.json

9. npm list
Shows installed packages.


### Mostly used nodejs modules
express      → Web server / REST APIs
axios        → HTTP requests / API calls
dotenv       → Environment variables
mysql2       → MySQL database connection
pg           → PostgreSQL database connection
mongoose     → MongoDB ODM
sequelize    → SQL database ORM
jsonwebtoken  → JWT authentication
bcrypt       → Password hashing
cors         → Enable Cross-Origin requests
helmet       → HTTP security headers
multer       → File uploads
nodemon      → Automatically restart Node.js server
socket.io    → Real-time communication / WebSockets
winston      → Application logging
joi          → Data validation
zod          → Data/schema validation
uuid         → Generate unique IDs
dayjs        → Date/time handling
fs           → File system operations
path         → File/directory paths
crypto       → Encryption / hashing / cryptography
events       → Event-driven programming
http         → Create HTTP servers
https        → Create HTTPS servers
url          → URL parsing/manipulation
