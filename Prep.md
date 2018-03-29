All the recipes are written with the assumption the GEDCOM file is loaded using GedWrap.

1. Create a new console project.
2. Add a reference in the project to SharpGedParser.dll and GedWrap.dll.
3. Add the line `using GedWrap;` to the Program.cs file
4. Add `using` statements for libraries used by most of the recipes.

### Basic program

All the recipes are implemented using the following program. The method `Recipe` will be replaced with the actual recipe code. You can change the name of the program, namespace, and so-on as you desire.

```
using System;
using GEDWrap;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Recipes
{
    class Program
    {
        static void Recipe(Forest f)
        {
        }

        static void Main(string[] args)
        {
            if (args.Length < 1)
            {
                Console.WriteLine("Usage: recipes <path to ged file>");
                return;
            }

            using (Forest f = new Forest())
            {
                f.LoadGEDCOM(args[0]);
                Recipe(f);
            }
        }
    }
}
```

[Cookbook](https://github.com/fire-eggs/YAGP/wiki/cookbook)

[Recipes](https://github.com/fire-eggs/YAGP/wiki/recipes)

[Home](https://github.com/fire-eggs/YAGP/wiki/home)