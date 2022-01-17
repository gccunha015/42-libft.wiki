## Definition
```c
void	*ft_memset(void *dest, int c, size_t len)
```

## Parameters
* `dest` is the string which the value will be set
* `c` is the value to be set
* `len` is the quantity of bytes to be set

## Description
Writes `len` bytes to `dest` with the value `c`.

## Return values
Returns the first memory address of `dest` as it was passed as an argument.

## My implementation
Writes `len` bytes to `dest` with the value `c` by iterating over `ptr` and decrementing `len`
```c
void	*ft_memset(void *dest, int c, size_t len)
{
        // auxiliary variable to iterate over 'dest' without losing the initial address
	unsigned char	*ptr;


	ptr = dest;
	while (len--)
		*(ptr++) = (unsigned char) c;
	return (dest);
}
```

## References
* [memset manual page](https://www.freebsd.org/cgi/man.cgi?query=memset&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)