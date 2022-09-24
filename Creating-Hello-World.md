This is a very short guide to making your first program in Sega Saturn.

```c
#include "sgl.h"
```
This include gives us access to the entire SGL library sega has created. The reference for this library can be found here [Sega SGL Reference](https://github.com/U-K-L/Schoolbell-Sega-Saturn/blob/main/Documentation/SGL%20Developer%20Manual%20Reference.pdf)

We need to tell the saturn where to start our program. By default C programs start with the main function. 

```c
int main(void)
{
    return 0;
}

```