Packet Handler Modules are used to create a dictionary of packet types and their corresponding packet handler implementation. They work for both clients and servers.

````csharp
public class DefaultPacketHandlerModule : PacketHandlerModuleBase
{
    public DefaultPacketHandlerModule()
    {
        this.AddPacketHandler<PingPacket, PingPacketHandler>();
    }
}
````

## Registering with Server
To register the module call the RegisterPacketHandlerModule<TPacketHandlerModule>() method on IServerBuilder.

### Example
````csharp
var server = new ServerBuilder()
                .RegisterPacketHandlerModule<DefaultPacketHandlerModule>()
                .Build();
````

## Registering with Client
To register the module call the RegisterPacketHandlerModule<TPacketHandlerModule>() method on IClientBuilder.