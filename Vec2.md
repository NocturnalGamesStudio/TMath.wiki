Vec2 is a 2 dimensional vector


The Vec2 struct is defined as:
```c
typedef struct Vec2{
    double x, y;
} Vec2;
```

Vec2 supports the following functions:

Adding two Vec2s together
```c
Vec2 vec2_add(Vec2 l, Vec2 r);
```

Subtracting two Vec2s
```c
Vec2 vec2_sub(Vec2 l, Vec2 r);
```

Multiplying two Vec2s
```c
Vec2 vec2_mul(Vec2 l, Vec2 r);
```

Multiplying a vector by a number
```c
Vec2 vec2_mulf(Vec2 l, double r);
```

Dividing two vectors
```c
Vec2 vec2_div(Vec2 l, Vec2 r);
```

Dividing a vector by a number
```c
Vec2 vec2_divf(Vec2 l, double r);
```

Check if 2 arrays are /exactly/ the same
```c
_Bool vec2_eq(Vec2 l, Vec2 r);
```

```c
// Gets the magnitude of a vector
double vec2_mag(Vec2 vec);
```

```c
// Gets a normalized version of the vector
Vec2 vec2_norm(Vec2 vec);
```

```c
// Gets the angle of a vector
double vec2_angle(Vec2 vec);
```

```c
// Moves a vector towards another vector by delta
Vec2 vec2_move_toward(Vec2 start, Vec2 end, double delta);
```

```c
// Converts a vec2 to a string.
// Call this first with buf as NULL and it will return the minimum size of a buffer needed to safely fill with the string version.
// Then call again with a buffer big enough to hold the result.
int vec2_str(Vec2 vec, char* buf);
```