### 1. How can you secure a web application?

- Use HTTPS everywhere (TLS).
- Input validation + output encoding → prevent SQLi, XSS.
- Use proper auth (hashed passwords with salt, JWT/session, MFA).
- Implement authorization (RBAC) on every protected route.
- Use security headers: CSP, HSTS, X-Frame-Options, X-Content-Type-Options.
- Keep dependencies and server patched; use rate limiting & logging.

---

### 2. How can the page loading time decrease?

- Minify and bundle CSS/JS; remove unused code.
- Compress images (WebP/AVIF) and use correct sizes.
- Enable Gzip/Brotli compression on server.
- Use browser caching + CDN.
- Lazy-load images and heavy components.
- Reduce number of HTTP requests (combine files where it makes sense).

---

### 3. How can data transfer speed increase?

- Use efficient data formats (JSON over XML; Protobuf/MessagePack where needed).
- Compress payloads (Gzip/Brotli).
- Use pagination, filtering, and projection (send only needed fields).
- Put servers closer to users (CDN, geo-replicated servers).
- Use HTTP/2 or HTTP/3, persistent connections, and keep-alive.

---

### 4. What are the benefits of using caching in a web application?

- Faster responses (data served from memory/disk, not DB every time).
- Reduces load on database and external APIs.
- Better scalability under high traffic.
- Can improve user experience with offline/near-instant pages (browser cache, service workers).
- Example tools: Redis, Memcached, browser cache, CDN cache.

---

### 5. How do you handle API rate limiting?

- Define limits (e.g., 100 requests/min per IP/user/token).
- Store counters (in Redis or in-memory distributed store).
- Reject extra requests with HTTP 429 (Too Many Requests).
- Use algorithms like fixed window, sliding window, or token bucket.
- Return headers like `X-RateLimit-Remaining` for transparency.

---

### 6. What are microservices and their advantages?

- **Microservices**: System split into small, independent services, each doing one business function, communicating over network (usually HTTP/REST, gRPC, messaging).
- **Advantages:**
    
    - Independent deployment and scaling.
        
    - Tech-stack freedom per service.
        
    - Fault isolation (one service failure doesn’t kill whole app).
        
    - Easier for teams to own services end-to-end.
        

---

### 7. How do you handle version control in team projects?

- Use Git (GitHub/GitLab/Bitbucket).
    
- Create branches per feature/bugfix; avoid committing directly to `main`.
    
- Use pull/merge requests with code reviews.
    
- Follow a branching model (Gitflow, trunk-based).
    
- Write meaningful commit messages; resolve merge conflicts early.
    
- Protect main branches with CI checks.
    

---

### 8. How do you implement continuous integration and deployment (CI/CD)?

- On every push/PR:
    
    - Run automated tests, linters, and build in a CI tool (GitHub Actions, Jenkins, GitLab CI).
        
- If all checks pass:
    
    - Automatically build artifacts / docker images.
        
    - Deploy to staging; run smoke tests.
        
    - Optionally auto-deploy to production (or manual approval).
        
- Use rollback strategy (previous stable version, blue-green/canary deploys).
    

---

### 9. How do you design effective user authentication systems?

- Use secure password storage (bcrypt/argon2 with salt).
    
- Input validation + account lockout to protect from brute force.
    
- Support secure flows: email/password, OAuth (Google, etc.).
    
- Use session cookies (HTTP-only, Secure, SameSite) or signed JWTs.
    
- Add MFA/OTP for sensitive actions.
    
- Implement password reset via time-limited token.
    

---

### 10. How do you implement effective search engine optimization (SEO)?

- Use meaningful titles, meta descriptions, and headings (`<h1>…<h3>`).
    
- Clean URLs with keywords, not IDs only.
    
- Fast loading, mobile-friendly, HTTPS.
    
- Use structured data (schema.org) where appropriate.
    
- Generate sitemaps and robots.txt correctly.
    
- Avoid duplicate content; use canonical tags.
    

---

### 11. Explain the difference between authentication and authorization.

- **Authentication**: “Who are you?” – verifying identity (login using password, OTP, OAuth).
    
- **Authorization**: “What are you allowed to do?” – permissions after identity is known (roles, access control).
    
- Order: Authentication happens first, then authorization.
    

---

### 12. What is “containerization” (e.g., using Docker) and why is it beneficial?

- **Containerization**: Packaging app + all dependencies into a lightweight, isolated unit (container).
    
- **Benefits:**
    
    - Same environment from dev to production (“it works on my machine” solved).
        
    - Faster startup than virtual machines.
        
    - Easy scaling and deployment (Kubernetes, Docker Swarm).
        
    - Better resource usage and isolation.
        

---

### 13. How do you ensure code maintainability and readability in a large project?

- Follow coding standards and style guides (ESLint, Prettier).
    
- Break code into small, focused modules and functions.
    
- Use clear naming and comments where logic is non-obvious.
    
- Write unit/integration tests and keep them green.
    
- Maintain good documentation and API contracts.
    
- Apply code reviews and refactor regularly.
    

---

### 14. Explain the difference between hashing and encryption in data security. When would you use each?

- **Hashing**:
    
    - One-way function; cannot (practically) get original data back.
        
    - Used for integrity checks and password storage.
        
    - Example: SHA-256, bcrypt.
        
- **Encryption**:
    
    - Two-way; data can be decrypted with key.
        
    - Used for confidentiality (storing or sending secrets).
        
    - Example: AES, RSA.
        
- **Use hashing** for passwords; **use encryption** for things like card numbers, tokens, files.
    

---

### 15. What is the significance of HTTP status codes in API responses?

- Indicate the result of a request:
    
    - 2xx: success (200 OK, 201 Created).
        
    - 3xx: redirection (301 Moved Permanently).
        
    - 4xx: client errors (400 Bad Request, 401 Unauthorized, 404 Not Found).
        
    - 5xx: server errors (500 Internal Server Error).
        
- Helps clients know how to handle response and debug issues.
    
- Makes APIs self-descriptive and consistent.
    

---

### 16. How do you ensure your project is mobile-friendly?

- Use responsive design (CSS Flexbox/Grid, media queries).
    
- Use relative units (`rem`, `%`) and fluid layouts.
    
- Make touch targets large enough; avoid hover-only interactions.
    
- Optimize performance on low-power devices (less JS, lighter images).
    
- Test on different screen sizes and devices (browser dev tools).
    

---

### 17. How do you track project progress in a team?

- Use project management tools (Jira, Trello, Asana, GitHub Projects).
    
- Break work into tasks/stories with clear acceptance criteria.
    
- Use sprints/kanban boards: To-Do → In Progress → In Review → Done.
    
- Daily/regular stand-ups; review burndown chart or board.
    
- Maintain documentation of milestones and deadlines.
    

---

### 18. What is load testing and why is it important?

- **Load testing**: Testing system behavior under expected or high user load.
    
- Checks response time, throughput, resource usage.
    
- Important to:
    
    - Detect performance bottlenecks before production.
        
    - Ensure system meets SLAs.
        
    - Plan capacity and scaling.
        
- Tools: JMeter, Locust, k6, Gatling.
    

---

### 19. What is latency in a network, and how can it be reduced?

- **Latency**: Time delay between sending a request and receiving the first byte of response.
    
- Reduction methods:
    
    - Place servers closer to users (CDN, regional data centers).
        
    - Optimize routing and reduce number of hops.
        
    - Use HTTP/2/3, keep-alive connections.
        
    - Reduce payload size and number of round-trips (batch requests, caching).
        

---

### 20. What is a session and how is it different from a token?

- **Session**:
    
    - Server stores user state; client holds session ID (usually in cookie).
        
    - Server memory/DB used; easy to revoke.
        
- **Token** (e.g., JWT):
    
    - Self-contained data signed by server; stored on client.
        
    - Server usually stateless (doesn’t store per-user session).
        
- Main difference: sessions are server-side stateful; tokens are often stateless and verifiable with a key.
    

---

### 21. What is the difference between horizontal and vertical scaling?

- **Vertical scaling**: Add more power to one machine (more CPU/RAM).
    
    - Simple but limited and can be expensive.
        
- **Horizontal scaling**: Add more machines/instances and distribute traffic.
    
    - Better for very high load and fault tolerance.
        
- Modern systems often use horizontal scaling (behind a load balancer).
    

---

### 22. What is the difference between black box and white box testing?

- **Black box testing**:
    
    - Tester doesn’t know internal code.
        
    - Focus on inputs and outputs (functional testing, UI testing).
        
- **White box testing**:
    
    - Tester knows internal structure.
        
    - Tests specific code paths, branches, conditions (unit tests, code coverage).
        
- Together they give better overall test coverage.
    

---

### 23. What is the purpose of using environment variables?

- Store configuration outside code: DB URLs, API keys, secrets, feature flags.
    
- Allows same code to run in dev/stage/prod with different settings.
    
- Keeps secrets out of source control.
    
- Commonly loaded via `.env` files or OS env vars.
    

---

### 24. What is database sharding?

- Splitting a large database into smaller pieces (shards), each holding a subset of data.
    
- Shards may be distributed across different servers.
    
- Benefits:
    
    - Handles very large datasets and high traffic.
        
    - Reduces load and improves performance.
        
- Needs a sharding key and logic to route queries to correct shard.
    

---

### 25. How do you handle time zone differences in web applications?

- Store all timestamps in UTC in database.
- Convert to user’s local time zone only at display layer (frontend or API).
- Use time-zone aware libraries (moment.js/dayjs with tz, Java Time, Python `pytz`/`zoneinfo`).
- Clearly show time zone in UI, especially for events and deadlines.
- Be careful with daylight-saving time; rely on libraries, not manual math.

---
