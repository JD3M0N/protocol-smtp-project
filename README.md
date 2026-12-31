<img src="https://raw.githubusercontent.com/JD3M0N/JD3M0N/main/assets/icon-mail.png" width="72" align="right" alt="">

# SMTP from scratch

**An SMTP client and server in Python, written on top of plain sockets.**

Computer Networks course, University of Havana, 2025.

## Features

- **Server** that attends several clients at once and follows the command flow of RFC 5321 (`HELO`, `MAIL FROM`, `RCPT TO`, `DATA`, `QUIT`).
- **Client** with several recipients and address validation, usable from the command line or from a Tkinter window.
- Messages with the headers and body described in RFC 5322.

It is a teaching project: it has no authentication, TLS or attachments.

## Getting started

Python 3.8+, with no extra packages. Start the server, which listens on `localhost:25`:

```bash
python src/server/server.py
```

And, in another terminal, one of the clients:

```bash
python src/client/cli.py   # command line
python src/client/gui.py   # window
```

See also the [HTTP client](https://github.com/JD3M0N/protocol-http-project) from the same course.

## License

MIT. See [LICENSE](LICENSE).
