## Description
Checks if the parameter `c` is an ASCII decimal digit.

## Implementation
```c
int	ft_isdigit(int c)
{
	return (c >= '0' && c <= '9');
}
```

## References
* [isdigit manual page](https://www.freebsd.org/cgi/man.cgi?query=isdigit&apropos=0&sektion=0&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)