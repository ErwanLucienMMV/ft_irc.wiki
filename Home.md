# ft_irc

A small IRC server written in **C++98**, built as part of the 42 curriculum.

The goal of `ft_irc` is to implement an IRC server capable of handling multiple clients, channels, authentication, commands, and message routing while respecting the IRC protocol.

Our server uses **`select()` for I/O multiplexing**.

---

## Wiki

- [Getting Started](Getting-Started)
  - How to build, launch and connect to the IRC server.

- [Architecture](Architecture)
  - Overview of the server architecture, main classes and how the different components interact.

- [I/O & `select()`](IO-and-select)
  - How the server handles multiple clients using `select()` and non-blocking sockets.

- [Client Management](Client-Management)
  - Client lifecycle, connections, disconnections and client state.

- [Channels](Channels)
  - Channel creation, membership, operators and channel-related rules.

- [IRC Commands](IRC-Commands)
  - Implemented commands and their behavior.

- [Protocol & Messages](Protocol-and-Messages)
  - IRC message format, parsing and server responses.

- [Networking](Networking)
  - Sockets, binding, listening, accepting connections and sending/receiving data.

- [Testing](Testing)
  - Manual tests, edge cases and useful commands for testing the server.

- [Debugging](Debugging)
  - Common problems, useful tools and debugging techniques.

---

## High-Level Architecture

```text
                    ┌─────────────────┐
                    │     Server      │
                    │                 │
                    │    select()     │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
          Client 1       Client 2       Client N
              │              │              │
              └──────────────┼──────────────┘
                             │
                             ▼
                         Channels