````csharp
var client = new ClientBuilder()
                .UseIp("127.0.0.1")
                .UseTcp(1000)
                .UseUdp(5000)
                .RegisterPacketHandler<PingPacket, ClientPingPacketHandler>()
                .Build();

client.Connect();
````