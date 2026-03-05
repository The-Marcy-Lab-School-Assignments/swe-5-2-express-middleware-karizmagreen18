# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

--- node:http runs the server, but Express adds a simpler layer on top so you don’t have to handle everything manually. With `node:http`, you have to manually write the routing logic and handle the response yourself, checking the request method, matching the URL, setting headers, and sending the data. With Express, you use built-in methods like `app.get()` and `res.json()`, and Express takes care of the repetitive setup behind the scenes, like routing, setting headers, and converting objects to JSON.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

--- In Express, **middleware** are functions that run **before the controller** and can check or modify the request, handle authentication, or do other tasks. A **controller** is a function that contains the **main logic** for a route and sends the final response. When a request comes in, it first goes through middleware, and then the controller handles it and returns the response.



## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

--- Query strings and route parameters are similar because they both send information from the client to the server through the URL, help the server decide what data to return, and are accessed through the req object in Express. The difference is that route parameters are part of the URL path and are used to identify a specific resource. Query strings come after a ? in the URL and are used to filter or modify results


## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:

--- A relative path like `/api/quotes` sends a request to the same server as the client application, while a full URL like `https://dog.ceo/api/breeds/image/random` sends a request to an external server. We avoid using `http://localhost:8080/api/quotes` because localhost only works on your machine and would not work when the app is deployed.