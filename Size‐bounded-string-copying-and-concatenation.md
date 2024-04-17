### size_t strlcpy(char *dst, const char *src, size_t size);
This function copies up to _size - 1_ bytes of src into dst and returns src's length. In other words, it writes _size_ bytes in dst: the first _size - 1_ bytes of src and a null character '\0' at the end. You can find this function in the [string.h](https://www.tutorialspoint.com/c_standard_library/string_h.htm) header.

<!--- Examples:
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;INPUT&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | &emsp;&emsp;&nbsp;&nbsp;OUTPUT&emsp;&nbsp;&emsp;&nbsp;&nbsp; |
|:------------------------------------:|:------:|

| dst | src | size | rvalue | new dst |
|:---:|:---:|:---:|:---:|:---:|
| "This is dst" | "Src is this" | 4 | 11 | "Src" | --->

### size_t strlcat(char *dst, const char *src, size_t size);
This function appends up to _size - strlen(dst) - 1_ bytes of src into dst and returns src's length plus the amount of bytes it tried to append. In other words, it will try to append src into dst: if dst's length is already greater than _size_, it won't do anything and it will return _size_ plus src's length; otherwise, it will concatenate _size - strlen(dst) - 1_ characters of src into dst and it will add a null character '\0' at the end.
You can find this function in the [string.h](https://www.tutorialspoint.com/c_standard_library/string_h.htm) header.