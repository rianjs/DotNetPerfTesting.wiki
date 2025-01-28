
## .NET 8 on M3 Mac

```
BenchmarkDotNet v0.13.12, macOS 15.2 (24C101) [Darwin 24.2.0]
Apple M3, 1 CPU, 8 logical and 8 physical cores
.NET SDK 8.0.100
  [Host]   : .NET 8.0.0 (8.0.23.53103), Arm64 RyuJIT AdvSIMD
  ShortRun : .NET 8.0.0 (8.0.23.53103), Arm64 RyuJIT AdvSIMD

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3  

```
| Method          | Mean          | Error       | StdDev    | Gen0   | Gen1   | Allocated |
|---------------- |--------------:|------------:|----------:|-------:|-------:|----------:|
| GetFields       | 1,112.1625 ns | 138.8404 ns | 7.6103 ns | 0.3510 | 0.0019 |    2936 B |
| GetCachedFields |     0.0544 ns |   0.0174 ns | 0.0010 ns |      - |      - |         - |
