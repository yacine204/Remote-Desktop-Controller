# Virtual_Mouse

Virtual Mouse using http (https://github.com/yacine204/http_c)

## Build

```
gcc main.c handlers/*.c -I handlers -o main $(pkg-config --cflags --libs libdrm gbm libpng)
```