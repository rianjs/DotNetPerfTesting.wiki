https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Collections/GuidTest.cs

``` ini

BenchmarkDotNet=v0.13.5, OS=macOS Ventura 13.2.1 (22D68) [Darwin 22.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET SDK=7.0.102
  [Host]     : .NET 7.0.2 (7.0.222.60605), X64 RyuJIT AVX2
  DefaultJob : .NET 7.0.2 (7.0.222.60605), X64 RyuJIT AVX2


```
|          Method |     Mean |    Error |   StdDev |
|---------------- |---------:|---------:|---------:|
|    ListContains | 13.45 ns | 0.083 ns | 0.074 ns |
|   ArrayContains | 13.47 ns | 0.293 ns | 0.301 ns |
| HashSetContains | 10.72 ns | 0.176 ns | 0.156 ns |
