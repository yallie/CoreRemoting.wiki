### .NET 8.0 — 2026-09-11

<!-- new + Connect + Disconnect ->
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

<!- -->

### .NET 9.0 — 2026-09-11

<!-- new + Connect + Disconnect ->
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

<!- -->

### .NET 9.0 — 2026-11-21

<!-- ->

```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
Intel Core i7-9750H CPU 2.60GHz (Max: 2.59GHz), 1 CPU, 12 logical and 6 physical cores
.NET SDK 10.0.303
  [Host]     : .NET 9.0.23 (9.0.23, 9.0.2326.52216), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 9.0.23 (9.0.23, 9.0.2326.52216), X64 RyuJIT x86-64-v3


```
| Method    | Setup            | Mean           | Median         | Gen0    | Gen1    | Allocated |
|---------- |----------------- |---------------:|---------------:|--------:|--------:|----------:|
| **Connect**   | **NamedPipe_Plain**  |     **3,193.0 μs** |     **3,171.8 μs** | **23.4375** |       **-** | **143.86 KB** |
| Method    | NamedPipe_Plain  |       511.7 μs |       517.2 μs | 17.5781 |       - | 113.48 KB |
| Property  | NamedPipe_Plain  |       408.3 μs |       409.9 μs | 15.6250 |       - |  99.29 KB |
| FireEvent | NamedPipe_Plain  |       387.9 μs |       389.8 μs | 15.6250 |  0.9766 |  97.13 KB |
| **Connect**   | **NamedPipe_Secure** |    **10,700.8 μs** |    **10,771.4 μs** | **46.8750** |       **-** | **288.77 KB** |
| Method    | NamedPipe_Secure |     4,073.2 μs |     4,065.1 μs | 31.2500 |       - | 199.57 KB |
| Property  | NamedPipe_Secure |     3,009.1 μs |     3,023.9 μs | 27.3438 |       - | 179.79 KB |
| FireEvent | NamedPipe_Secure |     4,006.8 μs |     4,006.3 μs | 27.3438 |       - | 176.26 KB |
| **Connect**   | **Null_Plain**       |     **2,904.2 μs** |     **2,913.5 μs** | **19.5313** |  **3.9063** | **123.23 KB** |
| Method    | Null_Plain       |       323.9 μs |       324.9 μs | 17.5781 |  0.9766 |  110.6 KB |
| Property  | Null_Plain       |       321.1 μs |       320.4 μs | 15.6250 |  0.9766 |  96.86 KB |
| FireEvent | Null_Plain       |       314.6 μs |       314.3 μs | 14.6484 |       - |  94.93 KB |
| **Connect**   | **Null_Secure**      |    **10,008.1 μs** |    **10,000.9 μs** | **31.2500** |       **-** | **263.42 KB** |
| Method    | Null_Secure      |     2,991.9 μs |     2,993.7 μs | 31.2500 |       - | 195.61 KB |
| Property  | Null_Secure      |     3,101.7 μs |     2,843.3 μs | 27.3438 |       - | 174.11 KB |
| FireEvent | Null_Secure      |     3,779.1 μs |     3,770.7 μs | 27.3438 |       - | 172.86 KB |
| **Connect**   | **Quic_Plain**       |    **11,254.6 μs** |    **11,229.6 μs** | **31.2500** |       **-** | **219.44 KB** |
| Method    | Quic_Plain       |       781.3 μs |       779.1 μs | 17.5781 |       - | 113.79 KB |
| Property  | Quic_Plain       |       755.9 μs |       752.0 μs | 15.6250 |       - |  99.84 KB |
| FireEvent | Quic_Plain       |       716.8 μs |       716.0 μs | 15.6250 |       - |   97.5 KB |
| **Connect**   | **Quic_Secure**      |    **17,628.3 μs** |    **17,676.4 μs** | **31.2500** |       **-** | **370.39 KB** |
| Method    | Quic_Secure      |     3,614.5 μs |     3,622.9 μs | 31.2500 |       - | 200.01 KB |
| Property  | Quic_Secure      |     3,522.1 μs |     3,531.6 μs | 23.4375 |       - | 180.26 KB |
| FireEvent | Quic_Secure      |     4,343.5 μs |     4,345.5 μs | 23.4375 |       - | 176.72 KB |
| **Connect**   | **Tcp_Plain**        | **2,103,927.6 μs** | **2,103,230.2 μs** |       **-** |       **-** | **417.22 KB** |
| Method    | Tcp_Plain        |       593.3 μs |       592.1 μs | 17.5781 |       - | 114.98 KB |
| Property  | Tcp_Plain        |       522.3 μs |       517.6 μs | 15.6250 |       - | 100.63 KB |
| FireEvent | Tcp_Plain        |       476.8 μs |       476.5 μs | 15.6250 |       - |  98.46 KB |
| **Connect**   | **Tcp_Secure**       | **2,108,930.9 μs** | **2,107,253.5 μs** |       **-** |       **-** | **538.27 KB** |
| Method    | Tcp_Secure       |     3,120.0 μs |     3,141.3 μs | 31.2500 |       - | 201.06 KB |
| Property  | Tcp_Secure       |     3,574.7 μs |     3,550.7 μs | 23.4375 |       - | 181.28 KB |
| FireEvent | Tcp_Secure       |     3,890.0 μs |     3,883.7 μs | 23.4375 |       - | 177.76 KB |
| **Connect**   | **Websocket_Plain**  |     **5,705.9 μs** |     **5,610.0 μs** | **31.2500** | **15.6250** | **236.78 KB** |
| Method    | Websocket_Plain  |       497.0 μs |       495.8 μs | 17.5781 |       - | 117.14 KB |
| Property  | Websocket_Plain  |       456.5 μs |       457.1 μs | 15.6250 |       - | 102.47 KB |
| FireEvent | Websocket_Plain  |       434.8 μs |       433.1 μs | 15.6250 |       - | 100.19 KB |
| **Connect**   | **Websocket_Secure** |    **13,140.4 μs** |    **12,074.2 μs** | **62.5000** |       **-** | **379.25 KB** |
| Method    | Websocket_Secure |     2,964.1 μs |     2,960.8 μs | 31.2500 |       - | 204.42 KB |
| Property  | Websocket_Secure |     3,019.4 μs |     3,035.3 μs | 27.3438 |       - |  184.2 KB |
| FireEvent | Websocket_Secure |     4,074.8 μs |     4,069.3 μs | 27.3438 |       - | 180.57 KB |

<!- -->

### .NET 9.0 — 2026-11-30

<!-- ->

```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
Intel Core i7-9750H CPU 2.60GHz (Max: 2.59GHz), 1 CPU, 12 logical and 6 physical cores
.NET SDK 10.0.303
  [Host]     : .NET 9.0.23 (9.0.23, 9.0.2326.52216), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 9.0.23 (9.0.23, 9.0.2326.52216), X64 RyuJIT x86-64-v3


```
| Method    | Setup            | Mean           | Gen0    | Gen1    | Allocated |
|---------- |----------------- |---------------:|--------:|--------:|----------:|
| **Connect**   | **NamedPipe_Plain**  |     **3,149.6 μs** | **23.4375** |       **-** | **153.45 KB** |
| Method    | NamedPipe_Plain  |       437.8 μs | 17.5781 |       - | 114.24 KB |
| Property  | NamedPipe_Plain  |       386.6 μs | 15.6250 |  0.9766 | 100.05 KB |
| FireEvent | NamedPipe_Plain  |       394.5 μs | 15.6250 |       - |  97.89 KB |
| **Connect**   | **NamedPipe_Secure** |     **8,662.4 μs** | **46.8750** |       **-** |  **313.9 KB** |
| Method    | NamedPipe_Secure |     2,180.5 μs | 27.3438 |       - | 177.15 KB |
| Property  | NamedPipe_Secure |     2,132.2 μs | 23.4375 |       - | 159.95 KB |
| FireEvent | NamedPipe_Secure |     2,124.7 μs | 23.4375 |       - | 157.08 KB |
| **Connect**   | **Null_Plain**       |     **2,536.0 μs** | **15.6250** |  **7.8125** | **127.91 KB** |
| Method    | Null_Plain       |       283.7 μs | 17.5781 |  0.9766 | 110.62 KB |
| Property  | Null_Plain       |       250.9 μs | 15.6250 |  0.9766 |  96.89 KB |
| FireEvent | Null_Plain       |       247.4 μs | 14.6484 |       - |  94.95 KB |
| **Connect**   | **Null_Secure**      |     **8,021.7 μs** | **31.2500** |       **-** | **253.25 KB** |
| Method    | Null_Secure      |     1,947.4 μs | 27.3438 |       - | 172.47 KB |
| Property  | Null_Secure      |     1,901.5 μs | 23.4375 |       - | 155.71 KB |
| FireEvent | Null_Secure      |     1,893.7 μs | 23.4375 |       - | 152.94 KB |
| **Connect**   | **Quic_Plain**       |     **8,980.3 μs** | **31.2500** |       **-** | **231.59 KB** |
| Method    | Quic_Plain       |       610.8 μs | 17.5781 |       - | 114.67 KB |
| Property  | Quic_Plain       |       600.1 μs | 15.6250 |       - | 100.42 KB |
| FireEvent | Quic_Plain       |       596.0 μs | 15.6250 |       - |  98.25 KB |
| **Connect**   | **Quic_Secure**      |    **14,815.1 μs** | **31.2500** |       **-** | **364.65 KB** |
| Method    | Quic_Secure      |     2,456.5 μs | 27.3438 |       - | 177.62 KB |
| Property  | Quic_Secure      |     2,402.6 μs | 23.4375 |       - | 160.39 KB |
| FireEvent | Quic_Secure      |     2,380.2 μs | 23.4375 |       - | 157.53 KB |
| **Connect**   | **Tcp_Plain**        | **2,106,850.3 μs** |       **-** |       **-** | **433.64 KB** |
| Method    | Tcp_Plain        |       467.0 μs | 17.5781 |       - |    115 KB |
| Property  | Tcp_Plain        |       424.1 μs | 15.6250 |       - | 100.81 KB |
| FireEvent | Tcp_Plain        |       413.0 μs | 15.6250 |       - |  98.64 KB |
| **Connect**   | **Tcp_Secure**       | **2,111,778.1 μs** |       **-** |       **-** | **554.88 KB** |
| Method    | Tcp_Secure       |     2,187.8 μs | 27.3438 |       - | 177.91 KB |
| Property  | Tcp_Secure       |     2,168.0 μs | 23.4375 |       - | 160.72 KB |
| FireEvent | Tcp_Secure       |     2,159.6 μs | 23.4375 |       - | 157.84 KB |
| **Connect**   | **Websocket_Plain**  |     **4,633.0 μs** | **39.0625** |  **7.8125** | **241.66 KB** |
| Method    | Websocket_Plain  |       449.1 μs | 17.5781 |       - | 117.16 KB |
| Property  | Websocket_Plain  |       409.2 μs | 15.6250 |       - |  102.6 KB |
| FireEvent | Websocket_Plain  |       399.7 μs | 15.6250 |  0.9766 | 100.39 KB |
| **Connect**   | **Websocket_Secure** |    **10,213.0 μs** | **62.5000** | **15.6250** | **377.71 KB** |
| Method    | Websocket_Secure |     2,173.9 μs | 27.3438 |       - | 181.27 KB |
| Property  | Websocket_Secure |     2,125.5 μs | 23.4375 |       - | 163.63 KB |
| FireEvent | Websocket_Secure |     2,141.2 μs | 23.4375 |       - | 160.65 KB |

<!- -->