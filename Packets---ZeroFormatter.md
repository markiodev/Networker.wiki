[ZeroFormatter](https://github.com/neuecc/ZeroFormatter).

This is a simple guide for getting started with creating a class for ZeroFormatter. You should consult their documentation for further help.

Packets should:
* Have a parameterless constructor.
* Have virtual properties.
* Add the Index attribute to each property.

````csharp
public class PingPacket
{
    [Index(1)]
    public virtual DateTime Time { get; set; }
}
````