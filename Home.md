#Welcome to the ezonwatch wiki!

It is reverse-engineering project of app level protocol for EZON watches.

## Introduction

It is a text-based protocol. What does it mean? It means all commands look like 20 bytes length message (max for ATT). Fist bytes are text (one letter per byte), for example, command to synchronise time starts with (in hex):
```
54494d45
T I M E
```
Enable or disable requests are usually `E` or `D`, and there is no strict rule where is this letter located. it can be in the middle or at the end of the message.

Response is usually the same text-based command with added `OK` at the end:
```
54494d454f4b
T I M E O K
```

Most of the requests and responses are less than 20 bytes, in this case rest of the message is filled with zeros.