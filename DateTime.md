Tests:

https://github.com/rianjs/DotNetPerfTesting/blob/master/PerfTesting/PerfTesting/DateAndTime/DateTimeTests.cs

``` ini

BenchmarkDotNet=v0.10.14, OS=macOS 10.15.3 (19D76) [Darwin 19.3.0]
Intel Core i7-8850H CPU 2.60GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET Core SDK=2.2.100
  [Host] : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT


```
|            Method |      Mean |     Error |   StdDev |    Median |
|------------------ |----------:|----------:|---------:|----------:|
|    GetDateTimeNow | 230.53 ns | 4.5480 ns | 7.344 ns | 230.06 ns |
| GetDateTimeUtcNow |  30.69 ns | 0.6821 ns | 1.979 ns |  29.98 ns |
