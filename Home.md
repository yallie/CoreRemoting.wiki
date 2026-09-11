## Benchmarks

### .NET 8.0 — 2026-09-11

<!-- new + Connect + Disconnect 
```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9445/25H2/2025Update/HudsonValley2)
Intel Core i7-9750H CPU 2.60GHz (Max: 2.59GHz), 1 CPU, 12 logical and 6 physical cores
.NET SDK 10.0.303
  [Host]     : .NET 8.0.31 (8.0.31, 8.0.3126.42015), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.31 (8.0.31, 8.0.3126.42015), X64 RyuJIT x86-64-v3


```
| Method    | Setup            | Mean           | Median         | Gen0    | Gen1    | Allocated  |
|---------- |----------------- |---------------:|---------------:|--------:|--------:|-----------:|
| **Connect**   | **NamedPipe_Plain**  |     **3,126.6 μs** |     **3,116.1 μs** | **19.5313** |  **3.9063** |  **129.09 KB** |
| Method    | NamedPipe_Plain  |       399.6 μs |       392.2 μs | 17.5781 |       - |  114.15 KB |
| Property  | NamedPipe_Plain  |       386.6 μs |       379.5 μs | 15.6250 |       - |   99.89 KB |
| FireEvent | NamedPipe_Plain  |       357.6 μs |       348.7 μs | 15.6250 |  0.9766 |   97.66 KB |
| **Connect**   | **NamedPipe_Secure** |     **8,835.3 μs** |     **8,832.1 μs** | **31.2500** |       **-** |  **257.28 KB** |
| Method    | NamedPipe_Secure |     2,778.0 μs |     2,783.7 μs | 31.2500 |       - |  200.46 KB |
| Property  | NamedPipe_Secure |     2,733.4 μs |     2,726.6 μs | 27.3438 |       - |  180.58 KB |
| FireEvent | NamedPipe_Secure |     2,725.0 μs |     2,733.5 μs | 27.3438 |       - |  177.01 KB |
| **Connect**   | **Null_Plain**       |     **2,357.2 μs** |     **2,350.3 μs** | **15.6250** |  **3.9063** |  **106.42 KB** |
| Method    | Null_Plain       |       264.4 μs |       264.2 μs | 17.5781 |  0.9766 |  110.68 KB |
| Property  | Null_Plain       |       232.4 μs |       232.2 μs | 15.6250 |  0.9766 |   96.84 KB |
| FireEvent | Null_Plain       |       224.0 μs |       223.9 μs | 14.6484 |  0.9766 |   94.87 KB |
| **Connect**   | **Null_Secure**      |     **8,224.1 μs** |     **8,264.1 μs** | **31.2500** | **15.6250** |  **232.14 KB** |
| Method    | Null_Secure      |     2,497.7 μs |     2,489.8 μs | 31.2500 |       - |   195.9 KB |
| Property  | Null_Secure      |     2,484.0 μs |     2,476.5 μs | 27.3438 |       - |  176.49 KB |
| FireEvent | Null_Secure      |     2,468.8 μs |     2,458.6 μs | 27.3438 |       - |  173.03 KB |
| **Connect**   | **Tcp_Plain**        | **2,074,426.8 μs** | **2,075,137.0 μs** |       **-** |       **-** | **1370.44 KB** |
| Method    | Tcp_Plain        |     1,059.7 μs |     1,062.3 μs | 62.5000 |  5.8594 |  389.95 KB |
| Property  | Tcp_Plain        |       991.1 μs |       991.4 μs | 60.5469 |  5.8594 |  372.79 KB |
| FireEvent | Tcp_Plain        |       982.0 μs |       983.8 μs | 58.5938 |  3.9063 |  366.94 KB |
| **Connect**   | **Tcp_Secure**       | **2,074,158.5 μs** | **2,074,422.5 μs** |       **-** |       **-** | **1511.77 KB** |
| Method    | Tcp_Secure       |     3,251.4 μs |     3,230.6 μs | 78.1250 |  7.8125 |  480.77 KB |
| Property  | Tcp_Secure       |     3,289.7 μs |     3,303.1 μs | 70.3125 |       - |  457.66 KB |
| FireEvent | Tcp_Secure       |     3,416.7 μs |     3,318.0 μs | 70.3125 |       - |  450.56 KB |
| **Connect**   | **Websocket_Plain**  |     **4,217.5 μs** |     **4,217.7 μs** | **31.2500** | **15.6250** |  **219.89 KB** |
| Method    | Websocket_Plain  |       400.3 μs |       400.9 μs | 17.5781 |       - |  117.66 KB |
| Property  | Websocket_Plain  |       362.2 μs |       361.6 μs | 15.6250 |       - |  103.04 KB |
| FireEvent | Websocket_Plain  |       362.8 μs |       362.3 μs | 15.6250 |  0.9766 |  100.89 KB |
| **Connect**   | **Websocket_Secure** |    **10,330.3 μs** |    **10,322.0 μs** | **46.8750** | **15.6250** |  **350.73 KB** |
| Method    | Websocket_Secure |     2,760.5 μs |     2,745.7 μs | 31.2500 |       - |  205.31 KB |
| Property  | Websocket_Secure |     2,705.9 μs |     2,704.4 μs | 27.3438 |       - |  184.99 KB |
| FireEvent | Websocket_Secure |     2,702.4 μs |     2,705.2 μs | 27.3438 |       - |  181.31 KB |

-->

### .NET 9.0 — 2026-09-11

<!-- new + Connect + Disconnect 
```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9445/25H2/2025Update/HudsonValley2)
Intel Core i7-9750H CPU 2.60GHz (Max: 2.59GHz), 1 CPU, 12 logical and 6 physical cores
.NET SDK 10.0.303
  [Host]     : .NET 9.0.20 (9.0.20, 9.0.2026.41315), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 9.0.20 (9.0.20, 9.0.2026.41315), X64 RyuJIT x86-64-v3


```
| Method    | Setup            | Mean           | Median         | Gen0    | Gen1    | Allocated  |
|---------- |----------------- |---------------:|---------------:|--------:|--------:|-----------:|
| **Connect**   | **NamedPipe_Plain**  |     **2,886.3 μs** |     **2,884.3 μs** | **19.5313** |  **3.9063** |  **127.46 KB** |
| Method    | NamedPipe_Plain  |       383.9 μs |       373.9 μs | 17.5781 |       - |  113.36 KB |
| Property  | NamedPipe_Plain  |       353.9 μs |       348.6 μs | 15.6250 |       - |   99.19 KB |
| FireEvent | NamedPipe_Plain  |       343.4 μs |       336.1 μs | 15.6250 |       - |   97.04 KB |
| **Connect**   | **NamedPipe_Secure** |     **9,104.2 μs** |     **9,035.3 μs** | **31.2500** |       **-** |  **255.57 KB** |
| Method    | NamedPipe_Secure |     2,827.0 μs |     2,827.4 μs | 31.2500 |       - |  199.46 KB |
| Property  | NamedPipe_Secure |     2,795.9 μs |     2,802.6 μs | 27.3438 |       - |  179.66 KB |
| FireEvent | NamedPipe_Secure |     2,806.4 μs |     2,812.4 μs | 27.3438 |       - |  176.17 KB |
| **Connect**   | **Null_Plain**       |     **2,270.5 μs** |     **2,274.5 μs** | **15.6250** |  **3.9063** |   **105.2 KB** |
| Method    | Null_Plain       |       257.9 μs |       256.6 μs | 17.5781 |  0.9766 |  109.89 KB |
| Property  | Null_Plain       |       224.6 μs |       224.8 μs | 15.6250 |       - |   96.14 KB |
| FireEvent | Null_Plain       |       222.5 μs |       222.1 μs | 14.6484 |       - |   94.25 KB |
| **Connect**   | **Null_Secure**      |     **8,391.9 μs** |     **8,416.7 μs** | **31.2500** | **15.6250** |  **230.71 KB** |
| Method    | Null_Secure      |     2,554.3 μs |     2,555.6 μs | 31.2500 |       - |  194.89 KB |
| Property  | Null_Secure      |     2,505.8 μs |     2,503.4 μs | 27.3438 |       - |  175.58 KB |
| FireEvent | Null_Secure      |     2,491.7 μs |     2,487.5 μs | 27.3438 |       - |  172.18 KB |
| **Connect**   | **Quic_Plain**       |     **8,601.1 μs** |     **8,568.0 μs** | **31.2500** |       **-** |  **230.06 KB** |
| Method    | Quic_Plain       |       700.1 μs |       700.0 μs | 17.5781 |       - |  113.94 KB |
| Property  | Quic_Plain       |       660.4 μs |       655.8 μs | 15.6250 |       - |   99.85 KB |
| FireEvent | Quic_Plain       |       652.9 μs |       651.9 μs | 15.6250 |       - |    97.7 KB |
| **Connect**   | **Quic_Secure**      |    **15,430.8 μs** |    **15,446.3 μs** | **31.2500** |       **-** |  **358.93 KB** |
| Method    | Quic_Secure      |     3,389.7 μs |     3,388.1 μs | 31.2500 |       - |  200.52 KB |
| Property  | Quic_Secure      |     3,256.9 μs |     3,260.8 μs | 23.4375 |       - |   180.6 KB |
| FireEvent | Quic_Secure      |     3,303.1 μs |     3,301.4 μs | 23.4375 |       - |  177.25 KB |
| **Connect**   | **Tcp_Plain**        | **2,071,732.7 μs** | **2,072,564.8 μs** |       **-** |       **-** | **1357.38 KB** |
| Method    | Tcp_Plain        |     1,082.8 μs |     1,080.6 μs | 62.5000 |  5.8594 |  386.98 KB |
| Property  | Tcp_Plain        |       984.8 μs |       980.5 μs | 60.5469 |       - |  370.85 KB |
| FireEvent | Tcp_Plain        |     1,004.8 μs |     1,006.0 μs | 58.5938 |  3.9063 |  368.54 KB |
| **Connect**   | **Tcp_Secure**       | **2,074,331.2 μs** | **2,073,516.3 μs** |       **-** |       **-** | **1666.09 KB** |
| Method    | Tcp_Secure       |     3,381.7 μs |     3,357.8 μs | 78.1250 |       - |  482.13 KB |
| Property  | Tcp_Secure       |     3,453.4 μs |     3,434.4 μs | 70.3125 |  7.8125 |  457.18 KB |
| FireEvent | Tcp_Secure       |     3,415.9 μs |     3,420.8 μs | 70.3125 |       - |     453 KB |
| **Connect**   | **Websocket_Plain**  |     **4,116.9 μs** |     **4,107.2 μs** | **31.2500** | **15.6250** |  **219.34 KB** |
| Method    | Websocket_Plain  |       399.2 μs |       400.4 μs | 17.5781 |       - |     117 KB |
| Property  | Websocket_Plain  |       362.6 μs |       362.6 μs | 16.6016 |  0.9766 |  102.52 KB |
| FireEvent | Websocket_Plain  |       357.4 μs |       356.9 μs | 15.6250 |  0.9766 |  100.26 KB |
| **Connect**   | **Websocket_Secure** |    **10,629.7 μs** |    **10,658.6 μs** | **46.8750** | **15.6250** |  **350.18 KB** |
| Method    | Websocket_Secure |     2,859.8 μs |     2,857.9 μs | 31.2500 |       - |  204.31 KB |
| Property  | Websocket_Secure |     2,832.6 μs |     2,821.3 μs | 27.3438 |       - |  184.07 KB |
| FireEvent | Websocket_Secure |     2,763.8 μs |     2,752.3 μs | 27.3438 |       - |  180.46 KB |
-->