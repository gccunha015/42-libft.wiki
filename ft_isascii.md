## Description
Checks if `c` is an ASCII character.

## My implementation
```c
int	ft_isascii(int c)
{
	return (c >= 0 && c <= 127);
}
```

## References
* [isascii manual page](https://www.freebsd.org/cgi/man.cgi?query=isascii&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ascii table](https://www.asciitable.com/)