# Tutorial 6 - Concurrency

## Commit 1 Reflection notes

In this step, I learned that a TCP connection from a browser can be handled by splitting the logic into a separate `handle_connection` function.  
Using `BufReader` with `.lines()` makes it easier to read each HTTP request line by line from the stream.  
The `.take_while(|line| !line.is_empty())` part is important because HTTP headers end at an empty line, so this marks the end of the request head.  
I also understood that this server is still single-threaded, so each incoming connection is processed one by one in the loop.  
Printing the parsed request helps me observe real browser request headers and understand how the browser communicates with the server before sending any response body.

## Commit 2 Reflection notes

In this commit, I learned how a server sends a valid HTTP response by providing a status line, headers, and body in one formatted string.  
Reading `hello.html` from disk using `fs::read_to_string` makes the response content easier to maintain compared to hardcoding HTML in Rust code.  
The `Content-Length` header is necessary so the browser knows exactly how many bytes to expect in the response body.  
The call to `stream.write_all` sends the final response bytes back through the same TCP connection that carried the request.  
This step helped me connect file I/O, HTTP protocol basics, and TCP stream writing into one request-response flow.
![Commit 2 screenshot](assets/images/commit2.png)

## Commit 3 Reflection notes

In this step, I changed the server behavior so it inspects only the first HTTP line (`request_line`) and decides the response based on route matching.  
I implemented selective response handling with a `match` expression that maps valid requests to `hello.html` and unknown paths to `404.html`.  
The refactoring into `(status_line, filename)` avoids duplicated response-building logic, so both success and error paths share one formatting and write flow.  
This makes the code cleaner, easier to maintain, and easier to extend later when adding more routes.  
I also learned that even simple routing logic already demonstrates why separating decision logic from response construction improves readability.
![Commit 3 screenshot](assets/images/commit3.png)

## Commit 4 Reflection notes

In this commit, I added a simulated slow endpoint (`/sleep`) by inserting `thread::sleep(Duration::from_secs(10))` before generating the response.  
This experiment shows the weakness of a single-threaded server: while one request is sleeping, other incoming requests must wait in line.  
By opening `/sleep` in one browser tab and `/` in another, I can directly observe that the fast route is blocked by the slow route.  
I now better understand that request latency in one handler can impact overall throughput when all requests are processed sequentially.  
This simulation gives a clear motivation for moving to a multithreaded server with a thread pool in the next milestone.
![Commit 4 screenshot](assets/images/commit4.png)

## Commit 5 Reflection notes

In this milestone, I implemented a `ThreadPool` so incoming connections are submitted as jobs instead of being executed directly on the main thread.  
The pool uses a channel (`mpsc`) to send jobs and uses `Arc<Mutex<Receiver<Job>>>` so multiple worker threads can safely pull tasks from one shared queue.  
With this model, a slow `/sleep` request only occupies one worker thread, while other workers can still serve normal requests concurrently.  
I also learned that implementing `Drop` for the pool allows a cleaner shutdown path by closing the sender and joining worker threads.  
This structure is more scalable and closer to how real servers limit thread creation while still handling many requests efficiently.

## Commit Bonus Reflection notes

In the bonus task, I added `ThreadPool::build(size) -> Result<ThreadPool, String>` as a fallible constructor to replace panic-first initialization.  
Compared to `new`, the `build` approach makes invalid configuration (like size 0) an explicit error that can be handled by the caller.  
This is safer for production-style code because it avoids crashing immediately and instead propagates useful error information.  
I also kept `new` as a convenience wrapper by delegating to `build(...).unwrap()`, so both styles are available.  
From this comparison, I learned that returning `Result` improves API design when failures are possible and expected.
