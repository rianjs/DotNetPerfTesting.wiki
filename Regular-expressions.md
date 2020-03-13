* https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/Strings/RegexTests.cs

``` ini

BenchmarkDotNet=v0.10.14, OS=macOS 10.15.3 (19D76) [Darwin 19.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET Core SDK=2.2.100
  [Host] : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT


```
|                        Method |         Mean |      Error |     StdDev |       Median |
|------------------------------ |-------------:|-----------:|-----------:|-------------:|
|                   GetCompiled | 15,411.80 ns | 287.764 ns | 295.512 ns | 15,395.47 ns |
|                 GetUncompiled |     56.93 ns |   1.196 ns |   1.715 ns |     57.00 ns |
|            StaticRegexIsMatch |    498.98 ns |   9.990 ns |  29.141 ns |    493.87 ns |
| CachedPrecompiledRegexIsMatch |    160.76 ns |   1.471 ns |   1.228 ns |    160.81 ns |
|  CachedUncompiledRegexIsMatch |    291.02 ns |   7.037 ns |  20.191 ns |    282.01 ns |
|           InlineInstantiation |    473.72 ns |   7.963 ns |   6.649 ns |    472.49 ns |
