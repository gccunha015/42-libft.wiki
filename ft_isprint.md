## Description
Checks if `c` is an ASCII printable character.

## Implementation
```c
int	ft_isprint(int c)
{
	return (c >= ' ' && c <= '~');
}
```

## References
* [isprint](https://www.freebsd.org/cgi/man.cgi?query=isprint&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)