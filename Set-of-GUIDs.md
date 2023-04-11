https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Collections/GuidTest.cs

``` ini

BenchmarkDotNet=v0.13.5, OS=macOS Ventura 13.2.1 (22D68) [Darwin 22.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET SDK=7.0.102
  [Host]     : .NET 7.0.2 (7.0.222.60605), X64 RyuJIT AVX2
  DefaultJob : .NET 7.0.2 (7.0.222.60605), X64 RyuJIT AVX2


```
|              Method |     Mean |    Error |   StdDev |
|-------------------- |---------:|---------:|---------:|
|        ListContains | 13.94 ns | 0.121 ns | 0.113 ns |
|  SortedListContains | 12.32 ns | 0.158 ns | 0.148 ns |
| SortedArrayContains | 13.39 ns | 0.287 ns | 0.319 ns |
|       ArrayContains | 13.26 ns | 0.158 ns | 0.148 ns |
|     HashSetContains | 10.92 ns | 0.245 ns | 0.335 ns |
|    ListBinarySearch | 12.60 ns | 0.230 ns | 0.300 ns |
