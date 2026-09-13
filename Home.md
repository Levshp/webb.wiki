<body>
  <h1>Guestbook API Documentation</h1>
  <p class="muted">Base URL: <code>http://localhost:8080</code></p>

  <h2>Overview</h2>
  <p>This API provides basic guestbook entry management:</p>
  <ul>
    <li>Check service health</li>
    <li>List guestbook entries</li>
    <li>Create a guestbook entry</li>
    <li>Fetch a single guestbook entry</li>
    <li>Delete a guestbook entry</li>
  </ul>

  <h2>Data Model</h2>
  <table>
    <thead>
      <tr>
        <th>Field</th>
        <th>Type</th>
        <th>Required</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>id</td><td>integer</td><td>yes</td><td>Unique entry ID</td></tr>
      <tr><td>name</td><td>string</td><td>yes</td><td>Visitor name</td></tr>
      <tr><td>email</td><td>string</td><td>yes</td><td>Visitor email</td></tr>
      <tr><td>website</td><td>string</td><td>yes</td><td>Visitor website</td></tr>
      <tr><td>message</td><td>string</td><td>yes</td><td>Guestbook message</td></tr>
      <tr><td>date</td><td>string (timestamp)</td><td>yes</td><td>Creation time</td></tr>
    </tbody>
  </table>

  <h2>Endpoints</h2>

  <h3><span class="badge">GET</span> /health</h3>
  <p>Health check endpoint.</p>

  <h4>Response</h4>
  <pre><code>ok</code></pre>

  <h3><span class="badge">GET</span> /guestbook</h3>
  <p>Returns all guestbook entries ordered by newest first.</p>

  <h4>Response 200</h4>
  <pre><code>[
  {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "website": "https://example.com",
    "message": "Hello world",
    "date": "2026-09-13T12:34:56Z"
  }
]</code></pre>

  <h3><span class="badge">POST</span> /guestbook</h3>
  <p>Creates a new guestbook entry.</p>

  <h4>Request Body</h4>
  <pre><code>{
  "name": "Alice",
  "email": "alice@example.com",
  "website": "https://example.com",
  "message": "Hello world"
}</code></pre>

  <h4>Validation</h4>
  <ul>
    <li>All fields are required</li>
    <li>Invalid JSON returns <code>400 Bad Request</code></li>
  </ul>

  <h4>Response 201</h4>
  <pre><code>{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com",
  "website": "https://example.com",
  "message": "Hello world",
  "date": "2026-09-13T12:34:56Z"
}</code></pre>

  <h3><span class="badge">GET</span> /guestbook/{id}</h3>
  <p>Returns a single guestbook entry by ID.</p>

  <h4>Path Parameters</h4>
  <table>
    <thead>
      <tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
    </thead>
    <tbody>
      <tr><td>id</td><td>integer</td><td>Guestbook entry ID</td></tr>
    </tbody>
  </table>

  <h4>Responses</h4>
  <ul>
    <li><code>200 OK</code> — Entry found</li>
    <li><code>400 Bad Request</code> — Invalid ID</li>
    <li><code>404 Not Found</code> — Entry does not exist</li>
  </ul>

  <h3><span class="badge">DELETE</span> /guestbook/{id}</h3>
  <p>Deletes a guestbook entry by ID.</p>

  <h4>Path Parameters</h4>
  <table>
    <thead>
      <tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
    </thead>
    <tbody>
      <tr><td>id</td><td>integer</td><td>Guestbook entry ID</td></tr>
    </tbody>
  </table>

  <h4>Responses</h4>
  <ul>
    <li><code>204 No Content</code> — Deleted successfully</li>
    <li><code>400 Bad Request</code> — Invalid ID</li>
    <li><code>404 Not Found</code> — Entry does not exist</li>
  </ul>

  <h2>Error Responses</h2>
  <table>
    <thead>
      <tr>
        <th>Status</th>
        <th>Meaning</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>400</td><td>Bad request / invalid input</td></tr>
      <tr><td>404</td><td>Resource not found</td></tr>
      <tr><td>500</td><td>Server or database error</td></tr>
    </tbody>
  </table>

  <h2>Example cURL</h2>
  <pre><code>curl http://localhost:8080/guestbook

curl -X POST http://localhost:8080/guestbook \
  -H "Content-Type: application/json" \
  -d '{
    "name":"Alice",
    "email":"alice@example.com",
    "website":"https://example.com",
    "message":"Hello world"
  }'</code></pre>
</body>
</html>
