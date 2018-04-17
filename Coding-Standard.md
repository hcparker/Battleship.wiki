# Coding Standard for battleship
* Coding standard, or coding convention is exceptionally important in a team project as it serves the following purposes:
* Creating a consistent look to the code, so the other team members can focus on the content, not layout
* Enabling other team members to understand the code more quickly by making assumptions based on previous experience, speeding up the overall development process
* Facilitating the process of modifying and maintaining the code during and after production
* Demonstrate C# best practices

### Do
* _PascalCasing_ for class names and method names **(e.g. PlayerActivity, PlayerStatistics)**
* _camelCasing_ for method arguments and local variables **(e.g. currentTurn, hitCoordinate)**
* Predefined type names instead of system type names **(e.g. Int16, Single, UInt64)**
* Noun or noun phrases to name a class **(e.g. Player, Submarine, Ship)**
* Interfaces prefix with the letter I. Interface names are noun (phrases) or adjectives **(e.g. IShipCollection)**
* Namespaces organised with a clearly defined structure
* Curly brackets vertically aligned 
* All member variables declared at the top of a class, with static variables at the very top
* Singular names used for enums

### Do Not / Avoid
* _Hungarian notation_ or any other type identification in identifiers **(e.g. iCounter, strName)**
* Screaming Caps for constants or readonly variables **(e.g. SHIPTYPE, SHIPCOUNT)**
* Abbreviations, with exceptions to abbreviations commonly used as names
* Underscores in identifiers, with exceptions to private static variables
* Explicitly specify a type of an enum or values of enums
*suffix enum names with Enum


In this project, we will adopt Microsoft C# coding convention to stay consistent with Microsoft's .NET Framework. The documentation and more information of such naming convention can be found here: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions
