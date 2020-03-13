Tests:

https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/DateAndTime/NodaTimeShootout.cs

``` ini

BenchmarkDotNet=v0.10.14, OS=macOS 10.15.3 (19D76) [Darwin 19.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET Core SDK=2.2.100
  [Host] : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT


```
|              Method |       Mean |     Error |   StdDev |   Median |
|-------------------- |-----------:|----------:|---------:|---------:|
|       DateTimeParse | 1,004.7 ns | 20.615 ns | 58.82 ns | 983.0 ns |
| InstantPatternParse |   363.5 ns |  7.166 ns | 14.96 ns | 358.5 ns |
