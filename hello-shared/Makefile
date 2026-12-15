CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc

all: hello libmessage.so

main.o: main.c message.h
	$(CC) -c main.c -o main.o

message.o: message.c message.h
	$(CC) -c -fPIC message.c -o message.o

libmessage.so: message.o
	$(CC) -shared message.o -o libmessage.so

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -o hello

clean:
	rm -f hello libmessage.so main.o message.o

.PHONY: all clean
