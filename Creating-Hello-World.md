These series of tutorials will go over some basic key points of creating games on sega saturn. There are some important notes about the format of these guides.

* Anything in **"Bold Quotations is a searchable term in a relevant document location in the documentation folder."** Sometimes it can be hard to know what very long manual to read from, so that will help you quickly jump to a topic if you have more interests.

* Occasionally I will take small screen shots of the game, or screen shots of the documents to explain more.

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
This will return 0 which indicates success to the Saturn. Which will immediately end our program and stall at the bios screen.

![SegaScreen](https://user-images.githubusercontent.com/21977538/192083897-e6795930-53e6-4c7d-ad1e-b241a665e83c.PNG)

```c
#include "sgl.h"
int main(void)
{
    return 0;
}
```
We need to instruct the Saturn to somehow clear the screen. [Fortunately, we can consult the manual for this!](https://github.com/U-K-L/Schoolbell-Sega-Saturn/blob/main/Documentation/SGL%20Developer%20Manual%20Reference.pdf) 

In there we can find a command name slInitSystem. slInitSystem initializes the SGL system, SGL is the graphics library, which in simple terms means slInitSystem clears the screen and starts the rendering process. 

slInitSystem takes in three arguments, one is the tv_mode. tv_mode is "**TV screen mode**" a 16 bit value (from 0-65,535). However, these values neatly align in an enum found.

```c
enum tvsz {
	TV_320x224 , TV_320x240 , TV_320x256 , TV_dummy1 ,
	TV_352x224 , TV_352x240 , TV_352x256 , TV_dummy2 ,
	TV_640x224 , TV_640x240 , TV_640x256 , TV_dummy3 ,
	TV_704x224 , TV_704x240 , TV_704x256 , TV_dummy4 ,

	TV_320x448 , TV_320x480 , TV_320x512 , TV_dummy5 ,
	TV_352x448 , TV_352x480 , TV_352x512 , TV_dummy6 ,
	TV_640x448 , TV_640x480 , TV_640x512 , TV_dummy7 ,
	TV_704x448 , TV_704x480 , TV_704x512 , TV_dummy8
    } ;
```
The Saturn has a number of processors, each with its own tasks. The [VDP2](https://github.com/U-K-L/Schoolbell-Sega-Saturn/blob/main/Documentation/VDP2%20Users%20Manual.pdf) is responsible for handling TV Screen Modes. This enum takes that value and instructs the VDP2 what screen mode to render at.

![ScreenModes](https://user-images.githubusercontent.com/21977538/192082779-e790d391-6cc8-4e02-a0d8-53dcc92a3a6e.PNG)

See: **TV Screen Mode** in VDP2 Users Manual for more info.

slInitSystem takes in three arguments, the next of which is the texture address. The texture address is the relative address of VDP1 memory, another processor within the saturn. In order to use this we can do the following: 
```c
#include "sgl.h"
exterm Texture tex_sample[];
```
This tex_sample can be used to initialize the graphics with a texture. For our use case we will ensure this is NULL, as we won't be using any texture. See: [**"List 7-5 sample_7_4: texture.c"**](https://github.com/U-K-L/Schoolbell-Sega-Saturn/blob/main/Documentation/SGL%20Developer%20Manual%20Tutorial.pdf)

The final argument is the Graphics processing unit specification. This essentially instructs how often the GPU updates. At a value of 1, it will update 60 times per second, 2 will be two drawing processes which is 30 times a second, and so on. 

We can see the entire SlInitSystem in more detail here: [**"Fig 8-4 Example of Using the Function “slInitSystem"**](https://github.com/U-K-L/Schoolbell-Sega-Saturn/blob/main/Documentation/SGL%20Developer%20Manual%20Tutorial.pdf)

Okay now, let's wrap that up and start coding again!


```c
#include "sgl.h"

int main(void)
{
    slInitSystem(TV_320x224, NULL, 1); // Initialize the system, set the video mode to 320x224, 60 FPS.
    return 0;
}

```

![BlackScreen (2)](https://user-images.githubusercontent.com/21977538/192084453-ce6a1127-000d-4619-9109-72bf8f1ee205.PNG)

We now have a black screen! Congratulations! Now let's try to print something to the screen.

We can use another function called **"slPrint"** this function takes in two arguments, the first being the string to print, the second being the location to print it at. The location can be done with the following command: SlLocate(x,y).

Let's also add a game loop as well:

```c
#include "sgl.h"
int main(void)
{
    slInitSystem(TV_320x224, NULL, 1); // Initialize the system, set the video mode to 320x224, 60 FPS.

    //Game loop.
    while(TRUE)
    {
        slPrint("Hello World!", slLocate(0,0));
    }
    return 0;
}

```

![HelloWorldSegaSaturn](https://user-images.githubusercontent.com/21977538/192084323-fbc44499-9e28-4b1c-b06d-f1bc70e96aec.png)




