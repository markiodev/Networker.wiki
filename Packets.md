By default packets use [ZeroFormatter](https://github.com/neuecc/ZeroFormatter). Please check their repository for the correct structure.

Packets should:
* Derive from PacketBase.
* Have a parameterless constructor.
* Have virtual properties.
* Add the Index attribute to each property.

````csharp
public class PingPacket : PacketBase
{
    [Index(2)]
    public virtual DateTime Time { get; set; }
}
````