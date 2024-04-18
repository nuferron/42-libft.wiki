These functions either convert a string to an integer (atoi) or an integer to an allocated string (itoa). Atoi can be found in the [stdlib.h](https://www.tutorialspoint.com/c_standard_library/stdlib_h.htm) header.

### int atoi(char *str)
It takes a string and converts it to an integer. It skips any possible whitespaces at the beginning of the string and accepts one sign (+-). If the string doesn't represent an integer, it will return the number until the invalid character or zero, if this invalid character appears before any number.

### char *itoa(int n)
It takes an integer and converts it to a string. If the allocation fails, it returns NULL.