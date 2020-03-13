* https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Collections/ExtensionMethods.cs

``` ini

BenchmarkDotNet=v0.10.14, OS=macOS 10.15.3 (19D76) [Darwin 19.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET Core SDK=2.2.100
  [Host] : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT


```
|                            Method |     Mean |     Error |    StdDev |   Median |
|---------------------------------- |---------:|----------:|----------:|---------:|
|     ArrayToListViaExtentionMethod | 82.71 ns | 1.7004 ns | 3.9409 ns | 81.41 ns |
|         ArrayToListViaConstructor | 65.86 ns | 2.1823 ns | 6.3659 ns | 63.42 ns |
|            ArrayToListViaAddRange | 67.68 ns | 0.9163 ns | 0.7651 ns | 67.36 ns |
| ArrayToListViaInitializedAddRange | 66.32 ns | 0.8153 ns | 0.7227 ns | 66.19 ns |
