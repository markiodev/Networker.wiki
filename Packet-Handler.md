Packet handlers are registered by the IOC container which means you can inject anything which has been registered. By default the PacketHandlerBase<TPacket> class requires the IPacketSerialiser.

Packet handling operations are executed asynchronously using a Task.

````csharp
public class PingPacketHandler : PacketHandlerBase<PingPacket>
{
    public PingPacketHandler(IPacketSerialiser serialiser)
        : base(serialiser)
    {
    }

    public override async Task Process(PingPacket packet, ISender sender)
    {
        sender.Send(new PingPacket
                    {
                        Time = packet.Time
                    });
    }
}
````