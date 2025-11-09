# Capstone Project Report — Network File Sharing (Server & Client)

## 1. Introduction
This project implements a TCP-based client–server application on Linux that enables authenticated users to list, download, and upload files.
It demonstrates socket programming, concurrency with threads, file I/O, and a simple application protocol with framed binary transfers.
Security is discussed and a basic XOR transformation is provided as a stepping stone to real encryption.

## 2. Objectives
- Build reliable server–client socket communication.
- Support multi-client concurrency with a thread-per-connection model.
- Implement authentication, file listing, downloads (GET), and uploads (PUT).
- Use clear framing for control lines and file payloads.
- Provide a maintainable C++17 codebase with utilities and documentation.

## 3. Block Diagram (Mermaid)
flowchart LR
  C(Client) <--> |TCP: AUTH, LIST, GET, PUT, QUIT| S(Server)
  S --> |Reads/Writes| FS[(Shared Folder)]
  S --> |Validates| U[(users.txt)]

## 4. Architecture & Design
- Transport: TCP sockets, line-oriented for control; exact byte transfers for files.
- Server: Accepts connections, authenticates, then serves commands in a loop. One thread per client.
- Client: REPL: reads input, sends command, handles responses, and manages downloads/uploads.
- Framing: readLine() for \n-terminated lines, recvAll()/sendAll() for exact bytes.
- Security: XOR transformation on file payloads (toggle with USE_XOR).

## 5. Implementation Plan (Day-wise mapping)
- Day 1: Socket setup and connect/accept flow.
- Day 2: File listing using opendir/readdir (regular files only).
- Day 3: Download (GET): size-prefixed payload response.
- Day 4: Upload (PUT): client sends size and payload; server stores file safely.
- Day 5: Authentication; multi-client threading; (optional) XOR toggle.

## 6. Testing
- Manual via CLI; verify GET and PUT with different sizes (0B, 1B, 1MB+).
- Test concurrent clients uploading/downloading.
- Validate error cases: missing file, invalid user, malformed commands.

## 7. Future Work
- Replace XOR with TLS (OpenSSL) or AES-GCM.
- Add resumable transfers and checksums.
- Add access control and per-user sandboxes.
- GUI client (Qt) and REST gateway.

## 8. References
- Linux man pages: socket(2), bind(2), listen(2), accept(2), recv(2), send(2).
