## Definition
```c
size_t	ft_strlen(const char *s)
```

## Parameters
* `s` is the string to find the length of

## Description
Computes the length of the null terminated string `s`.

## Return values
Returns the length of the string `s`.

## My implementation
Computes the length of `s` by iterating over it and incrementing `len`
```c
size_t	ft_strlen(const char *s)
{
        // length of 's'
	size_t	len;


	len = 0;
	while (s[len])
		len++;
	return (len);
}
```

## References
* [strlen manual page](https://www.freebsd.org/cgi/man.cgi?query=strlen&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)