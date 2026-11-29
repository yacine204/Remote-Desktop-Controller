# Remote-Desktop-Controller

A lightweight remote mouse controller written in C, using HTTP for communication.

Built on top of my HTTP implementation: http_c.

## Build

```
gcc main.c handlers/*.c -I handlers -o main $(pkg-config --cflags --libs libdrm gbm libpng)
```