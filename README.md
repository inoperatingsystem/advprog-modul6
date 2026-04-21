# Tutorial 6 - Concurrency

## Commit 1 Reflection notes

In this step, I learned that a TCP connection from a browser can be handled by splitting the logic into a separate `handle_connection` function.  
Using `BufReader` with `.lines()` makes it easier to read each HTTP request line by line from the stream.  
The `.take_while(|line| !line.is_empty())` part is important because HTTP headers end at an empty line, so this marks the end of the request head.  
I also understood that this server is still single-threaded, so each incoming connection is processed one by one in the loop.  
Printing the parsed request helps me observe real browser request headers and understand how the browser communicates with the server before sending any response body.
