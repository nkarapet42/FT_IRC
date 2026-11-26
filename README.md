# ft_irc

An IRC server written in C++ as a two-person 42 project. It accepts multiple clients over TCP and works with standard IRC clients (tested with KVIrc and `nc`).

## Features

- TCP server on a single thread: `socket` / `bind` / `listen` / `accept`, one `poll()` loop for the listening socket and every client
- Connection registration with `PASS`, `NICK`, `USER`
- Channels: `JOIN`, `PART`, `TOPIC`, `INVITE`, `KICK`, `MODE` (invite-only, topic lock, key, operator, user limit)
- Messaging: `PRIVMSG` and `NOTICE` to users and channels, `WHO`, `QUIT`
- Numeric replies and error codes for invalid commands and parameters
- Bonus: file transfer between clients (`DCC SEND`)
- Bonus: a bot answering `!HELP`, `!MOTD`, `!TIME`, `!WEATHER`

## Build and run

```sh
make
./ircserv <port> <password>
```

Connect with any IRC client, or:

```sh
nc -C 127.0.0.1 6667
PASS <password>
NICK alice
USER alice 0 * :Alice
JOIN #general
```

## Code layout

| File | Purpose |
|---|---|
| `Server.cpp/.hpp` | Socket setup, `poll()` loop, client I/O, command dispatch |
| `Server_Commands_Part*.cpp` | IRC command handlers |
| `Server_Transfer.cpp`, `FileTransfer.*` | File transfer |
| `Client.*`, `Channel.hpp` | Client and channel state |
| `Bot.*` | Bot commands |

## Authors

Narek Karapetyan (server core, socket/poll loop, most commands, bot, file transfer) and Adeline Eminian (JOIN, MODE, numeric replies).
