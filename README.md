# advprog-modul6

Tutorial Web Server — based on Chapter 20 of *The Rust Programming Language* book. Reflection notes per milestone below.

## Commit 1 Reflection notes

So in this first one I just got the server to listen on `127.0.0.1:7878` and print out whatever the browser sends. `TcpListener::bind` gives us the listener, then `listener.incoming()` yields a stream per connection. Each stream gets passed to `handle_connection`, which wraps it in a `BufReader` and reads line by line with `.lines()`, stops at the empty line with `take_while`, and collects everything into a `Vec<String>`.

What was cool is seeing that HTTP is literally just text over TCP — no magic, just `GET / HTTP/1.1` and a bunch of headers. I also noticed the browser sometimes fires multiple connections per visit (favicon requests, retries), which is why "Connection established!" prints more than once.

## Commit 2 Reflection notes

For Milestone 2 I made `handle_connection` actually send something back instead of just reading. The response is built from three parts: a status line `HTTP/1.1 200 OK`, a `Content-Length` header from `contents.len()`, and the HTML body loaded via `fs::read_to_string("hello.html")`. Those get joined with `\r\n` (plain `\n` won't cut it for HTTP) and shipped over with `stream.write_all(response.as_bytes())`.

The neat takeaway is how little code you need to go from raw socket to a rendering page in the browser. The `Content-Length` header matters more than I thought — without it the browser can just hang waiting for more bytes. Also it's obvious now why the tutorial splits *reading the file* from *building the response*: one is about content, the other is about HTTP framing.

![Commit 2 screen capture](commit2ss.png)
