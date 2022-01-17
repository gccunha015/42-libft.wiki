## Description
Converts a lowercase letter `c` to its corresponding uppercase.

## Implementation
```c
int	ft_toupper(int c)
{
	if (ft_islower(c))
		return (c - 32);
	return (c);
}

static int	ft_islower(int c)
{
	return (c >= 'a' && c <= 'z');
}
```

## References
* [toupper manual page](https://www.freebsd.org/cgi/man.cgi?query=toupper&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)