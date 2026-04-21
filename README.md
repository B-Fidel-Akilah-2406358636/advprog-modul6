# advprog-modul6

Tutorial Web Server — based on Chapter 20 of *The Rust Programming Language* book. Reflection notes per milestone below.

## Commit 1 Reflection notes

So in this first one I just got the server to listen on `127.0.0.1:7878` and print out whatever the browser sends. `TcpListener::bind` gives us the listener, then `listener.incoming()` yields a stream per connection. Each stream gets passed to `handle_connection`, which wraps it in a `BufReader` and reads line by line with `.lines()`, stops at the empty line with `take_while`, and collects everything into a `Vec<String>`.

What was cool is seeing that HTTP is literally just text over TCP — no magic, just `GET / HTTP/1.1` and a bunch of headers. I also noticed the browser sometimes fires multiple connections per visit (favicon requests, retries), which is why "Connection established!" prints more than once.

## Commit 2 Reflection notes

For Milestone 2 I made `handle_connection` actually send something back instead of just reading. The response is built from three parts: a status line `HTTP/1.1 200 OK`, a `Content-Length` header from `contents.len()`, and the HTML body loaded via `fs::read_to_string("hello.html")`. Those get joined with `\r\n` (plain `\n` won't cut it for HTTP) and shipped over with `stream.write_all(response.as_bytes())`.

The neat takeaway is how little code you need to go from raw socket to a rendering page in the browser. The `Content-Length` header matters more than I thought — without it the browser can just hang waiting for more bytes. Also it's obvious now why the tutorial splits *reading the file* from *building the response*: one is about content, the other is about HTTP framing.

![Commit 2 screen capture](commit2ss.png)

## Commit 3 Reflection notes

Milestone 3 was about not always returning `hello.html` no matter what. The refactor pulls the request line out (just the first line from `BufReader::lines()`) and uses a `match`-style `if/else` to pick both the `status_line` and the `filename`: `GET / HTTP/1.1` gets the normal `200 OK` with `hello.html`, anything else gets `404 NOT FOUND` with `404.html`. After that the response assembly and `write_all` are unchanged.

The reason the refactor is needed is duplication — before this, I'd be copy-pasting the whole "read file → format response → write" block twice, once per route. By picking `(status_line, filename)` up front and reusing the same response-building code, only the parts that actually differ between routes (status code + file) are branched on. Visiting `/` still shows `Hello!`, and any other URL like `/bad` renders the 404 page.

![Commit 3 screen capture](commit3ss.png)

## Commit 4 Reflection notes

Milestone 4 adds a `/sleep` route that calls `thread::sleep(Duration::from_secs(10))` before responding. The whole point is to make the bottleneck of a single-threaded server obvious: if I open two browser tabs and hit `/sleep` first, the second tab hitting `/` just sits there waiting, even though `/` is basically instant. The reason is the `for stream in listener.incoming()` loop processes one connection at a time — `handle_connection` has to fully return before the next request is even picked up.

This is a pretty clear motivation for Milestone 5. A real server can't have one slow client freeze everyone else, so we need to run handlers on separate threads (or some kind of async runtime). Good to actually *feel* the problem before throwing a ThreadPool at it.

## Commit 5 Reflection notes

Milestone 5 introduces a `ThreadPool` in `src/lib.rs` so the server can handle multiple requests in parallel. On startup, `ThreadPool::new(4)` spins up 4 `Worker` threads that all share a single `mpsc::Receiver<Job>` wrapped in `Arc<Mutex<...>>`. Each worker loops forever, locks the mutex, grabs the next `Job` (a `Box<dyn FnOnce() + Send + 'static>`) off the channel, and runs it. In `main`, instead of calling `handle_connection(stream)` directly, I hand it to `pool.execute(|| handle_connection(stream))`, which boxes the closure and sends it through the channel for whichever worker is free.

The main insight is how the pieces fit: `mpsc` alone only allows one consumer, so wrapping the receiver in `Arc<Mutex<_>>` is what lets multiple workers pull from the same queue safely. Now if I hit `/sleep` in one tab, the other three workers are still free to serve `/` instantly instead of blocking behind the slow request. Capping the pool at 4 also matters — it prevents a denial-of-service where unlimited threads get spawned under load. It's a nicely small abstraction that solves the exact problem Milestone 4 demonstrated.

## Commit Bonus Reflection notes

For the bonus I added a `build` function as an alternative constructor to `new`. The difference is mostly about failure handling: `new(size)` follows the Rust convention that a `new` shouldn't really fail, so passing `size = 0` just panics via `assert!`. `build(size)` instead returns `Result<ThreadPool, PoolCreationError>`, so a caller can recover gracefully from a bad config value (say, a `0` read from a config file) instead of crashing the whole process. I refactored the shared setup into a private `build_inner` so both constructors reuse the same code.

In `main.rs` I switched from `ThreadPool::new(4)` to `ThreadPool::build(4).unwrap()` to actually use it. The comparison is: `new` is ergonomic when the size is a hardcoded constant (like `4`) because the panic is effectively "programmer error caught early", but `build` is the better choice when the size comes from runtime input where zero is a plausible mistake. Same pattern shows up in the standard library — e.g. `String::from_utf8` returns `Result` while `String::new` can't fail.




