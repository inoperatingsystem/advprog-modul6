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
