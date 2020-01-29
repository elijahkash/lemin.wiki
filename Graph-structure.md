## Types

```
typedef __uint32_t	t_uint;
typedef __int32_t	t_int;
```

## Structures

```
typedef struct			s_graph
{
	t_node **restrict	nodes;
	void *restrict		mem;
	size_t			size;
	t_uint			start;
	t_uint			end;
}				t_graph;
```

```
typedef struct		s_node
{
	t_uint		count_connects	: 30;
	t_uint		marked		: 1;
	t_uint		in_queue	: 1;
	t_uint		separate	: 1;
	t_uint		marked_sep	: 1;
	t_uint		parent		: 30;
	t_int		weight		: 31;
	t_uint		in_new_way	: 1;
}			t_node;

# define MARKED_IN		0
# define MARKED_OUT		1
```

```
typedef struct			s_connect
{
	t_uint			dst	: 30;
	t_int			state	: 2;
}				t_connect;

# define CONNECT_BASE_STATE	1
# define CONNECT_NEGATIVE	-1
# define CONNECT_FORBIDDEN	0
```