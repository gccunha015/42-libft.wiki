# Singly Linked Lists
This part is about the Singly Linked List data structure.

The data structure:
```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}		t_list;
```

Functions grouped by functionality:

| create element | retrieve information | delete element | iterate list |
| :------------: | :------------------: | :------------: | :----------: |
| [ft_lstnew] | [ft_lstsize] | [ft_lstdelone] | [ft_lstiter] |
| [ft_lstadd_front] | [ft_lstlast] | [ft_lstclear] | [ft_lstmap] |
| [ft_lstadd_back] ||||

[ft_lstnew]: https://github.com/gccunha015/42-libft/wiki/ft_lstnew
[ft_lstadd_front]: https://github.com/gccunha015/42-libft/wiki/ft_lstadd_front
[ft_lstsize]: https://github.com/gccunha015/42-libft/wiki/ft_lstsize
[ft_lstlast]: https://github.com/gccunha015/42-libft/wiki/ft_lstlast
[ft_lstadd_back]: https://github.com/gccunha015/42-libft/wiki/ft_lstadd_back
[ft_lstdelone]: https://github.com/gccunha015/42-libft/wiki/ft_lstdelone
[ft_lstclear]: https://github.com/gccunha015/42-libft/wiki/ft_lstclear
[ft_lstiter]: https://github.com/gccunha015/42-libft/wiki/ft_lstiter
[ft_lstmap]: https://github.com/gccunha015/42-libft/wiki/ft_lstmap