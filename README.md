# HTTP Server in Python

A small HTTP/1.1 server written directly on Python sockets, with no web framework. It parses requests by hand, handles each connection on its own thread, and supports gzip responses and file uploads. Built as part of the CodeCrafters "Build your own HTTP server" challenge.

## Endpoints

| Method | Path | Response |
| --- | --- | --- |
| GET | `/` | `200 OK` with an empty body |
| GET | `/echo/{text}` | Returns `{text}` as `text/plain`; gzip-compressed when the client sends `Accept-Encoding: gzip` |
| GET | `/user-agent` | Returns the request's `User-Agent` header |
| GET | `/files/{name}` | Returns the file from the base directory, or `404` |
| POST | `/files/{name}` | Writes the request body to the file and returns `201 Created` |

Any other path returns `404 Not Found`.

## How it works

- `parse_request` reads from the socket in chunks and walks through the request line, headers and body, using `Content-Length` to know when the body is complete.
- `handle_request` routes on the path and writes the status line, headers and body back to the socket.
- `main` listens on `localhost:4221` and starts a thread per connection.

## Run it

Requires Python 3.8 or newer.

```bash
python3 -m app.main --directory /tmp/files
```

Then, from another terminal:

```bash
curl -i http://localhost:4221/echo/hello
curl -i -H "Accept-Encoding: gzip" http://localhost:4221/echo/hello --output -
curl -i http://localhost:4221/user-agent
curl -i -X POST --data "some content" http://localhost:4221/files/note.txt
curl -i http://localhost:4221/files/note.txt
```

`--directory` sets where `/files/` reads and writes. It defaults to the current directory.
