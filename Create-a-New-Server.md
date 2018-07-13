The ServerBuilder class provides various methods to help create an instance of IServer.

````csharp
var server = new ServerBuilder()
                .UseTcp(10000)
                .UseUdp(5000)
                .UseLogger<ConsoleLogger>()
                .SetLogLevel(LogLevel.Info)
                .RegisterPacketHandlerModule<DefaultPacketHandlerModule>()
                .RegisterPacketHandlerModule<ExamplePacketHandlerModule>()
                .Build();

server.Start();
````