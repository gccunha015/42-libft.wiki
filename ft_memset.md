## Description
Writes `len` bytes with the value `c` to `dest`.

## Implementation
```c
void	*ft_memset(void *dest, int c, size_t len)
{
        // auxiliary pointer to 'dest'
	unsigned char	*ptr;

	ptr = dest;
	// iterates 'dest' 'len' times
	while (len--)
		// sets the value of 'c' in 'dest'
		*(ptr++) = (unsigned char) c;
	// returns the first memory address of 'dest'
	return (dest);
}
```

## References
* [memset manual page](https://www.freebsd.org/cgi/man.cgi?query=memset&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)