These functions receive a variable and writes it in a specific file descriptor. They don't check if the file descriptor is valid or if [write](https://linux.die.net/man/2/write) is successfull.

### void putchar_fd(char c, int fd)
It writes the character c in the file descriptor fd.

### void putstr_fd(char *str, int fd)
It writes the string str in the file descriptor fd.

### void putendl_fd(char *str, int fd)
It writes the string str, followed by a newline character '\n', in the file descriptor fd.

### void putnbr_fd(int n, int fd)
It writes the number n in the file descriptor fd.