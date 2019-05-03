Change your Unity project to target .NET 4.*

![](https://user-images.githubusercontent.com/5882976/56599960-98673300-65ef-11e9-99e1-3d357a2609d3.png)

• Create a new C# project which references Networker and targets .NET 4.7.2
• Set to Release
• Build
• Go to output and copy the .DLL files, put them into a folder in your Unity project called Plugins
• Create new script for your network code in unity project which derives from MonoBehavior