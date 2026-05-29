# Reflection

1. CORS Explained: In your own words, explain what a CORS error is and why it occurs in a typical MERN stack application with separate client and server repositories. Describe two different strategies a developer could use to resolve CORS issues during local development.
Cross-Origin resouce sharing is a security feature built into web browsers to stop malicious scripts on one website from making unauthorized requests to a different domain.

In a typical MERN stack(Mongo, Express, React, and Node)setup, developers ofen split the frontend and backend into separate repositories and environments.
the Client(React) http://localhost:3000
The server(Node/Express) http://localhost:5000

Because these use different port numbers, the browser views them as separate "origins".
When the React app tries to fetch data from the Node server, the browser gets suspicious. 
Unless the server explicitly tells the browser that the specific origin (localhost:3000) is allowed, the browser will block the request and throw a CORS error.
Interestingly, the request often actually reaches the server, but the browser prevents the client-side code from ever seeing the data

Fix these issues during development, a developer can use these two strategies
  - Set CORS Headers on the Backend
  - Use a Reverse Proxy

2. Environment Management: Why is it considered a bad practice to hardcode API URLs directly into client-side React code? Explain how environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package).
  - Security reasons. Sensitive information should not be written directly in the code. If code is pushed to GitHub then every one can see it.
  - Different environments need different URLs
  - Hard to maintain
  - Risk of mistakes

3. Data Fetching Trade-offs: The lessons covered both the native fetch API and the axios library for making API requests. Based on the resources and your own understanding, describe one key advantage of using axios over fetch for a complex application.
Axios is helpful in complex applications because it reduces repeated code and gives built-in features like automatic JSON parsing and better error handling, while Fetch usually needs more manual code