# Welcome to the DonutEngine wiki!

### General Information
This engine is something i made to learn how to program. I want learn different programming concepts and patterns. Anyone willing to help with the project is very much welcome to help.


I have ADD and keeping track of everything and thinking everything through is not something i am very good at. But i tend to get there eventualy.

I want to learn about using all functionality on github. For example i would love to set up tasks and train myself to keep track of all that stuff. 


### Getting Started

Create a Console project as a folder outside of the "Engine" folder.
In your .proj file Include the Engine.csproj file.

then inside the program.cs file the was created. copy this:

```
using Engine;
using Template;
using static Raylib_cs.Raylib;

static class Program
{
    static Game game = new TemplateGame();
    public static void Main(string[] args)
    {
        game.InitGame(args);
    }
}
```



TemplateGame() inherits from the[ "Game" ](https://github.com/staledonuts/DonutEngine/blob/main/Engine/Game.cs)class and initializes a lot of base functions.

You should create your own in your game project.







