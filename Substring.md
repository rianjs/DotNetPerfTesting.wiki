* https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Strings/SubstringTests.cs

``` ini

BenchmarkDotNet=v0.10.14, OS=macOS 10.15.3 (19D76) [Darwin 19.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET Core SDK=2.2.100
  [Host] : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT


```
|                      Method |           Mean |          Error |         StdDev |         Median |
|---------------------------- |---------------:|---------------:|---------------:|---------------:|
|         CountSmallWithSplit |       329.0 ns |      6.2441 ns |      6.1326 ns |       327.1 ns |
|           CountBigWithSplit |   161,043.4 ns |    822.9877 ns |    769.8231 ns |   160,816.8 ns |
| CountSmallWithCompiledRegex |       142.0 ns |      2.9760 ns |      3.1843 ns |       141.0 ns |
|   CountBigWithCompiledRegex |       146.0 ns |      0.3473 ns |      0.2900 ns |       146.0 ns |
|         CountSmallWithRegex |     2,120.4 ns |     39.5695 ns |     63.8974 ns |     2,089.0 ns |
|           CountBigWithRegex |     2,088.3 ns |     86.2667 ns |     76.4732 ns |     2,053.1 ns |
|   CountSmallWithStaticRegex |       281.3 ns |      6.1845 ns |      9.0651 ns |       277.9 ns |
|     CountBigWithStaticRegex |       288.6 ns |      5.7494 ns |      8.2456 ns |       287.4 ns |
|  SearchBigWithCompiledRegex | 1,409,335.4 ns | 15,798.1605 ns | 14,004.6564 ns | 1,406,761.4 ns |
|          SearchBigWithRegex |       226.2 ns |      4.1769 ns |      3.9070 ns |       226.6 ns |
