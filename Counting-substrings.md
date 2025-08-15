* https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Strings/CountSubstringTests.cs

## .NET 8 on M3 Mac

```
BenchmarkDotNet v0.13.12, macOS 15.6 (24G84) [Darwin 24.6.0]
Apple M3, 1 CPU, 8 logical and 8 physical cores
.NET SDK 9.0.102
  [Host]   : .NET 8.0.12 (8.0.1224.60305), Arm64 RyuJIT AdvSIMD
  ShortRun : .NET 8.0.12 (8.0.1224.60305), Arm64 RyuJIT AdvSIMD

Job=ShortRun  IterationCount=3  LaunchCount=1  
WarmupCount=3
```
| Method                                          | Mean          | Error          | StdDev        | Gen0     | Gen1     | Gen2    | Allocated |
|------------------------------------------------ |--------------:|---------------:|--------------:|---------:|---------:|--------:|----------:|
| CountSmallWithSplit                             |     145.47 ns |      52.673 ns |      2.887 ns |   0.0362 |        - |       - |     304 B |
| CountBigWithSplit                               |  70,195.45 ns |   1,014.625 ns |     55.615 ns |  13.1836 |   0.1221 |       - |  111058 B |
| CountSmallWithCompiledRegex                     |     127.17 ns |      11.029 ns |      0.605 ns |   0.0668 |        - |       - |     560 B |
| CountBigWithCompiledRegex                       |  40,968.35 ns |   1,228.648 ns |     67.346 ns |  19.4702 |   6.4697 |       - |  162880 B |
| CountSmallWithRegex                             |     416.44 ns |      28.401 ns |      1.557 ns |   0.3018 |   0.0014 |       - |    2528 B |
| CountBigWithRegex                               |  49,697.54 ns |     573.123 ns |     31.415 ns |  19.6533 |   4.8828 |       - |  164848 B |
| CountSmallWithStaticRegex                       |     154.42 ns |       6.199 ns |      0.340 ns |   0.0668 |        - |       - |     560 B |
| CountBigWithStaticRegex                         |  50,995.54 ns |   1,418.728 ns |     77.765 ns |  19.4702 |   6.4697 |       - |  162880 B |
| SearchBigWithCompiledRegex                      | 156,275.62 ns |  23,917.472 ns |  1,310.997 ns |   0.7324 |   0.2441 |       - |    7209 B |
| SearchBigWithRegex                              |     303.82 ns |      27.919 ns |      1.530 ns |   0.2351 |   0.0010 |       - |    1968 B |
| CountSmallWithIndexOf                           |   1,224.49 ns |     287.452 ns |     15.756 ns |        - |        - |       - |         - |
| CountBigWithIndexOf                             | 553,913.28 ns | 652,206.259 ns | 35,749.626 ns |        - |        - |       - |       1 B |
| CountSmallWithIndexOfOrdinal                    |      18.93 ns |       0.359 ns |      0.020 ns |        - |        - |       - |         - |
| CountBigWithIndexOfOrdinal                      |   8,662.05 ns |     247.811 ns |     13.583 ns |        - |        - |       - |         - |
| CountSmallWithSpan                              |      17.71 ns |       0.826 ns |      0.045 ns |        - |        - |       - |         - |
| CountBigWithSpan                                |   8,227.29 ns |     238.431 ns |     13.069 ns |        - |        - |       - |         - |
| CountSmallWithReplace                           |      37.33 ns |       1.225 ns |      0.067 ns |   0.0258 |        - |       - |     216 B |
| CountBigWithReplace                             |  24,644.55 ns |   2,354.555 ns |    129.061 ns | 146.3013 | 146.3013 | 24.3835 |   87963 B |
| CountSmallWithIndexOfOrdinalIgnoreCase          |      20.47 ns |       1.238 ns |      0.068 ns |        - |        - |       - |         - |
| CountBigWithIndexOfOrdinalIgnoreCase            |  10,462.84 ns |     598.543 ns |     32.808 ns |        - |        - |       - |         - |
| CountSmallWithIndexOfCurrentCultureIgnoreCase   |   1,329.19 ns |     359.874 ns |     19.726 ns |        - |        - |       - |         - |
| CountBigWithIndexOfCurrentCultureIgnoreCase     | 536,435.56 ns |  20,232.508 ns |  1,109.012 ns |        - |        - |       - |       1 B |
| CountSmallWithIndexOfInvariantCulture           |   1,216.64 ns |     276.202 ns |     15.140 ns |        - |        - |       - |         - |
| CountBigWithIndexOfInvariantCulture             | 523,153.66 ns | 197,288.251 ns | 10,814.035 ns |        - |        - |       - |       1 B |
| CountSmallWithIndexOfInvariantCultureIgnoreCase |   1,314.57 ns |     185.706 ns |     10.179 ns |        - |        - |       - |         - |
| CountBigWithIndexOfInvariantCultureIgnoreCase   | 534,426.47 ns |  51,154.216 ns |  2,803.935 ns |        - |        - |       - |       1 B |
