* https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Strings/StringBuilderTests.cs

``` ini

BenchmarkDotNet=v0.10.14, OS=macOS 10.15.3 (19D76) [Darwin 19.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET Core SDK=2.2.100
  [Host] : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT


```
|                          Method |        Mean |     Error |    StdDev |      Median |
|-------------------------------- |------------:|----------:|----------:|------------:|
|               StringConstructor |   117.12 ns |  2.284 ns |  2.889 ns |   118.00 ns |
|               BuilderWithAppend |   142.65 ns |  3.012 ns |  5.658 ns |   141.37 ns |
|                   PerfectBuffer |    53.28 ns |  1.762 ns |  5.083 ns |    52.49 ns |
|                     NaiveBuffer |    63.91 ns |  1.974 ns |  5.757 ns |    61.87 ns |
|          BigChunkWithTruncation | 1,426.63 ns | 30.852 ns | 54.034 ns | 1,412.05 ns |
|        SmallChunkWithTruncation |   180.55 ns |  3.777 ns |  3.709 ns |   180.68 ns |
|   BigChunkWithConditionalAppend | 1,422.85 ns | 18.616 ns | 16.502 ns | 1,417.22 ns |
| SmallChunkWithConditionalAppend |   179.62 ns |  4.050 ns | 11.554 ns |   174.70 ns |
