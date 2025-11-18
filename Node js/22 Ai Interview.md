


# 🔹 Core Node.js & Backend

### 1. Explain the event loop in Node.js.

- **Definition**: Node.js is single-threaded, but it uses the **event loop** (powered by libuv) to handle asynchronous tasks without blocking the main thread.
    
- **How it works**:
    
    1. JS code runs on a single thread.
        
    2. When async tasks like I/O, DB queries, or timers are triggered, they are delegated to background workers.
        
    3. Once done, their callbacks are queued in the **event loop phases** (timers → pending callbacks → idle → poll → check → close callbacks).
        
    4. The event loop executes them when the call stack is empty.
        
- **Example**: