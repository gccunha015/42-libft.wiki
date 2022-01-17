## Description
Computes the length of the null terminated string `s`.

## Implementation
```c
size_t	ft_strlen(const char *s)
{
	// length of 's'
	size_t	len;


	len = 0;
	// iterates 's' by incrementing 'len'
	while (s[len])
		len++;
	// returns the calculated lenght of 's' until its first '\0' character
	return (len);
}
```

## References
* [strlen manual page](https://www.freebsd.org/cgi/man.cgi?query=strlen&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)