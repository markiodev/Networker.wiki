## Configuring the logger
The logger can be configured using the ILoggingBuilder provided by Microsoft.Extensions.Logging.

````csharp
var server = new ServerBuilder()
                .ConfigureLogging(loggingBuilder =>
                                    {
                                        loggingBuilder.AddConsole();
                                        loggingBuilder.SetMinimumLevel(
                                            LogLevel.Debug);
                                    })
                .Build();
````

## Using the Logger
The Logger can be injected into our packet handler through the constructor.

````csharp
public class PingPacketHandler : PacketHandlerBase<PingPacket>
{
    private readonly ILogger logger;

    public PingPacketHandler(ILogger<PingPacketHandler> logger, IPacketSerialiser serialiser)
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