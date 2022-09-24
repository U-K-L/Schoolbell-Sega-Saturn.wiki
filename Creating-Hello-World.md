This is a very short guide to making your first program in Sega Saturn.

```c
#include "sgl.h"
```
This include gives us access to the entire SGL library sega has created. The reference for this library can be found here [Sega SGL Reference](https://github.com/U-K-L/Schoolbell-Sega-Saturn/blob/main/Documentation/SGL%20Developer%20Manual%20Reference.pdf)

We need to tell the saturn where to start our program. By default C programs start with the main function. 

```c
#include "sgl.h"
int main(void)
{
    return 0;
}
```
This will return 0 which indicates success to the Saturn. Which will immediately end our program and stall at the bios screen. We don't want this now do we?

```c
#include "sgl.h"
int main(void)
{
    return 0;
}
```
We need to instruct the saturn to somehow clear the screen. [Fortunately, we can consult the manual for this!](https://github.com/U-K-L/Schoolbell-Sega-Saturn/blob/main/Documentation/SGL%20Developer%20Manual%20Reference.pdf) 
