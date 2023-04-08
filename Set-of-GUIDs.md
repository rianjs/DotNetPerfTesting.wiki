https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Collections/GuidTest.cs

``` ini

BenchmarkDotNet=v0.13.5, OS=macOS Ventura 13.2.1 (22D68) [Darwin 22.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET SDK=7.0.102
  [Host]     : .NET 7.0.2 (7.0.222.60605), X64 RyuJIT AVX2
  DefaultJob : .NET 7.0.2 (7.0.222.60605), X64 RyuJIT AVX2


```
|           Method |     Mean |    Error |   StdDev |
|----------------- |---------:|---------:|---------:|
|     ListContains | 13.94 ns | 0.179 ns | 0.167 ns |
|    ArrayContains | 13.30 ns | 0.218 ns | 0.204 ns |
|  HashSetContains | 10.20 ns | 0.248 ns | 0.459 ns |
| ListBinarySearch | 12.48 ns | 0.051 ns | 0.045 ns |
