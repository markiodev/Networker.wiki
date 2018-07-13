A type of Logger can be registered with either the client or server by calling the UseLogger method. By default we provide the ConsoleLogger.

````csharp
var server = new ServerBuilder()
                .UseTcp(10000)
                .UseLogger<ConsoleLogger>()
                .SetLogLevel(LogLevel.Info)
                .Build();
````

## Using the Logger
The Logger can be injected into our packet handler through the constructor.

````csharp
public class PingPacketHandler : PacketHandlerBase<PingPacket>
{
    private readonly ILogger logger;

    public PingPacketHandler(ILogger logger, IPacketSerialiser serialiser)
        : base(serialiser)
    {
        this.logger = logger;
    }

    public override async Task Process(PingPacket packet, ISender sender)
    {
        this.logger.Debug("Received a ping packet from " + sender.EndPoint);
    }
}
````

## Log Types
**Debug**
> Information interesting for Developers, when trying to debug a problem.

**Info**
> Information interesting for Support staff trying to figure out the context of a given error.

**Error**
> Problems and Errors depending on level of damage.