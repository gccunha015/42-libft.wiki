## Definition
```c
int	ft_isprint(int c)
```

## Parameters
* `c` is the value to be tested

## Description
Checks if the parameter `c` is an ASCII printable character.

## Return values
If the check is true, returns `1`.  
Otherwise returns `0`.

## My implementation
Checks if `c` is an ASCII printable character
```c
int	ft_isprint(int c)
{
	return (c >= ' ' && c <= '~');
}
```

## References
* [isprint manual page](https://www.freebsd.org/cgi/man.cgi?query=isprint&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)