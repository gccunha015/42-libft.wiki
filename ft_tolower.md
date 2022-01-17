## Description
Converts a uppercase letter `c` to its corresponding lowercase.

## Implementation
```c
int	ft_tolower(int c)
{
	if (ft_isupper(c))
		return (c + 32);
	return (c);
}

static int	ft_isupper(int c)
{
	return (c >= 'A' && c <= 'Z');
}
```

## References
* [tolower manual page](https://www.freebsd.org/cgi/man.cgi?query=tolower&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)