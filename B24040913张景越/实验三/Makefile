cc = gcc
cflags = -Wall -g
all: chdir file_display file_list

file_display: file_display.o
	$(cc) -o file_display file_display.c

chdir: chdir.o
	$(cc) -o chdir chdir.c

file_list: file_list.o
	$(cc) -o file_list file_list.c


%.o: %.c
	$(cc) $(cflags) -c $< -o $@  ##compile the source file into an object file
 
clean:
	rm -f *.o chdir file_display file_list   ##clean up the directory by removing object files and executables

.PHONY: all clean    ##This line declares that "all" and "clean" are not actual files, but rather commands that should always be executed when called.