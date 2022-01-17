## Definition
```c
int	ft_isdigit(int c)
```

## Parameters
* `c` is the value to be tested

## Description
Checks if the parameter `c` is an ASCII decimal digit.

## Return values
If the check is true, returns `1`.  
Otherwise returns `0`.

## My implementation
Checks if `c` is a decimal digit
```c
int	ft_isdigit(int c)
{
	return (c >= '0' && c <= '9');
}
```

## References
* [isdigit manual page](https://www.freebsd.org/cgi/man.cgi?query=isdigit&apropos=0&sektion=0&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)