> <br /> **Table of Contents** :
>
> *[1. What is CORS?](#what_is_cors)* <br />
> *[2. How CORS Works (Preflight Request)](#preflight_request)* <br />
> *[3. Public Domain Headers](#public_domain_headers)* <br />
> <br />

<br />
<br />

# 1. What is CORS? <a id="what_is_cors"></a>

**CORS (Cross-Origin Resource Sharing)** is a mechanism which uses additional **HTTP headers** to let a server tell the browser whether a web app running on one **origin** is allowed to access its resources from a **different origin**.

An **origin** is the combination of **protocol**, **domain** and **port**. So `http://localhost:3000` and `http://localhost:5000` are different origins, even though they are on the same machine.

**Note** : CORS is enforced by the **browser**. It does not protect an API from requests made by other clients such as Postman or another server.

<br />
<br />

# 2. How CORS Works (Preflight Request) <a id="preflight_request"></a>

Before sending certain cross-origin requests (such as a `PUT` or `DELETE` request, or a `POST` request with a JSON body), the browser sends a **Preflight Request** (`OPTIONS`) to the server to check whether the cross-origin request is allowed. The server responds with additional CORS headers, and if allowed, the browser proceeds to send the actual request.

**Simple requests**, such as a plain `GET` or a basic HTML form `POST`, are sent directly **without** a preflight. The browser still checks the CORS headers on the response before letting the web app read it.

<br />

```mermaid
sequenceDiagram
    participant Client as Client Browser
    participant Server as Server
    Client->>Server: 1. Preflight Request (OPTIONS)
    Server-->>Client: 2. OPTIONS Response (Additional CORS Headers)
    Client->>Server: 3. Actual Request (e.g. POST with JSON)
    Server-->>Client: 4. Actual Response (with CORS Headers)
```

<br />
<br />

# 3. Public Domain Headers <a id="public_domain_headers"></a>

Public domains like **Google Fonts** mostly set the following header so that any web application can access their resources:

```http
Access-Control-Allow-Origin: *
```

**Note** : The `*` wildcard does not work for requests that include credentials such as cookies. In that case the server must return the specific origin along with `Access-Control-Allow-Credentials: true`.

<br />

**Ref** : [*How to Use CORS in Node.js with Express*](https://www.section.io/engineering-education/how-to-use-cors-in-nodejs-with-express/) | [*CORS Explained (Video)*](https://www.youtube.com/watch?v=tcLW5d0KAYE)

---
