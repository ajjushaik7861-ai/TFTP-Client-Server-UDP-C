# TFTP Client-Server File Transfer using UDP in C

A lightweight TFTP client and server written in C for Linux. It uploads and downloads files over UDP using 512-byte blocks and an acknowledgement for every DATA packet, following the basics of RFC 1350.

![Demo](docs/demo.png)
<!-- Add a terminal screenshot of a successful PUT and GET -->

## Features

- Upload files from client to server (PUT) and download from server to client (GET)
- UDP socket programming with POSIX socket APIs
- Stop-and-wait protocol with an ACK for every DATA packet
- 512-byte block transfers
- Transfer modes: normal (default), octet (binary) and netascii (text, converts `\n` to `\r\n`)
- Error packets and error handling
- Interactive command-line client

## Tech Stack

C | GCC | Linux (Ubuntu / WSL) | UDP | POSIX sockets

## Project Structure

```
TFTP-Project/
├── client/
│   ├── tftp_client.c
│   ├── tftp_client.h
│   ├── tftp.c
│   └── tftp.h
├── server/
│   ├── tftp_server.c
│   ├── tftp.c
│   └── tftp.h
└── README.md
```

## Packet Formats and Opcodes

| Opcode | Meaning |
|---|---|
| 1 | RRQ (read request) |
| 2 | WRQ (write request) |
| 3 | DATA |
| 4 | ACK |
| 5 | ERROR |

- **RRQ / WRQ:** Opcode (2 bytes) | Filename | Mode
- **DATA:** Opcode | Block number | Data (up to 512 bytes)
- **ACK:** Opcode | Block number
- **ERROR:** Opcode | Error code | Error message

## How It Works

**PUT (client uploads):** the client sends WRQ, the server replies ACK, then the client sends DATA 1, DATA 2 and so on, and the server ACKs each block. The transfer ends when a block is smaller than 512 bytes.

**GET (client downloads):** the client sends RRQ, the server sends DATA blocks, and the client ACKs each block until the last short block.

## Build and Run

```bash
# Terminal 1: server
cd server
gcc tftp_server.c tftp.c -o server
./server          # listens on port 6969

# Terminal 2: client
cd client
gcc tftp_client.c tftp.c -o client
./client
```

## Client Commands

| Command | Action |
|---|---|
| `connect` | Connect to the server |
| `put` | Upload a file |
| `get` | Download a file |
| `mode` | Change transfer mode |
| `exit` | Disconnect |

## Sample Output

```
Server: TFTP Server listening on port 6969...
        Received block 1
        Received block 2
        FILE RECEIVED SUCCESSFULLY

Client: Sent block 1
        Sent block 2
        FILE SENT SUCCESSFULLY
```

## Testing

| File type | Size | Mode | Result |
|---|---|---|---|
| [.txt] | [ ] | netascii | [Pass] |
| [.jpg] | [ ] | octet | [Pass] |
<!-- Add rows after you test. Compare md5sum of the original and the received file. -->

## System Calls Used

`socket()`, `bind()`, `sendto()`, `recvfrom()`, `open()`, `read()`, `write()`, `lseek()`, `close()`, `unlink()`

## Limitations

- No timeout or retransmission yet, so packet loss is not recovered
- Single client at a time

## Future Work

- Timeout and retransmission
- Multi-client support (thread-based server)
- File integrity check (CRC), progress bar, logging, IPv6

## What I Learned

UDP socket programming, client-server design, reliable transfer with stop-and-wait, packet design, and Linux file and system calls.

## Author

**MD Abdul Azeez**, Embedded Systems | Firmware Developer (B.Tech ECE)
[LinkedIn](https://linkedin.com/in/md-abdul-azeez-424211280) | mdabdulazeez1602@gmail.com
