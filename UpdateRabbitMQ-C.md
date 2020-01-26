First install cmake for windows

Go to the root  project directory and type:


```
#!bash

mkdir build && cd build
set OPENSSL_ROOT_DIR=C:\drainware\drainwarelibs\OpenSSL64
cmake ..
cmake --build .
```

References: https://github.com/alanxz/rabbitmq-c