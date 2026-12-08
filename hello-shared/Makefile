CROSS_COMPILE ?= aarch64-linux-gnu-
CC := $(CROSS_COMPILE)gcc

CFLAGS := -Wall -O2
LIB_CFLAGS := $(CFLAGS) -fPIC
LDFLAGS := -L.
LDLIBS := -lmessage
RPATH := -Wl,-rpath,'$$ORIGIN'

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(LIB_CFLAGS) -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

hello: main.o libmessage.so
	$(CC) $(LDFLAGS) $(RPATH) -o hello main.o $(LDLIBS)

clean:
	rm -f hello libmessage.so main.o message.o

.PHONY: all clean
