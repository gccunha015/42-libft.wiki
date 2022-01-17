## Description
Writes `len` bytes with the value `c` to `dest`.

## My implementation
```c
void	*ft_memset(void *dest, int c, size_t len)
{
        // auxiliary variable to iterate 'dest' without losing the initial address
	unsigned char	*ptr;

	ptr = dest;
	// iterates 'dest' 'len' times
	while (len--)
		*(ptr++) = (unsigned char) c;
	return (dest);
}
```

## References
* [memset manual page](https://www.freebsd.org/cgi/man.cgi?query=memset&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)