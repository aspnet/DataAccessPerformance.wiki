# Database-only tests

! The database-only tests were run without using the private networking link, so all numbers are lower than they should be (explaining why web is faster than db)

<table>
 <col>
 <col>
 <col span="4">
 <tr>
  <td></td>
  <td></td>
  <td colspan="4" align="middle">Threads</td>
 </tr>
 <tr>
  <td></td>
  <td></td>
  <td>64</td>
  <td>96</td>
  <td>128</td>
  <td>256</td>
 </tr>
 <tr>
  <td rowspan="4" align="middle">Windows</td>
  <td>JDBC (sync)</td>
  <td>109358</td>
  <td>121188</td>
  <td>123782</td>
  <td>124397</td>
 </tr>
 <tr>
  <td>Npgsql sync</td>
  <td>104719</td>
  <td>97986</td>
  <td>91940</td>
  <td>63892</td>
 </tr>
 <tr>
  <td>Npgsql async</td>
  <td>108204</td>
  <td>108894</td>
  <td>111277</td>
  <td>100632</td>
 </tr>
 <tr>
  <td>Peregrine (async)</td>
  <td>113204</td>
  <td>117263</td>
  <td>120179</td>
  <td></td>
 </tr>
 <tr>
  <td rowspan="3">Linux</td>
  <td>JDBC</td>
  <td>118588</td>
  <td>122036</td>
  <td>122778</td>
  <td>123125</td>
 </tr>
 <tr>
  <td>Npgsql sync</td>
  <td>64249</td>
  <td>33630</td>
  <td>28246</td>
  <td></td>
 </tr>
 <tr>
  <td>Npgsql async</td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
</table>

# Web database tests

<table>
 <col>
 <col>
 <col span="4">
 <tr>
  <td></td>
  <td></td>
  <td colspan="4" align="middle">Threads</td>
 </tr>
 <tr>
  <td></td>
  <td></td>
  <td>64</td>
  <td>96</td>
  <td>128</td>
  <td>256</td>
 </tr>
 <tr>
  <td rowspan="3" align="middle">Windows</td>
  <td>Npgsql async</td>
  <td>123284/91</td>
  <td>124532/91</td>
  <td>124683/91</td>
  <td>123890/91</td>
 </tr>
 <tr>
  <td>Npgsql sync</td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>Peregrine (async)</td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td rowspan="4">Linux</td>
  <td>Npgsql async</td>
  <td>99495</td>
  <td>93808</td>
  <td>100055</td>
  <td>98615</td>
 </tr>
 <tr>
  <td>Npgsql sync</td>
  <td>51444</td>
  <td>18746</td>
  <td>6883</td>
  <td>638</td>
 </tr>
 <tr>
  <td>Peregrine (async)</td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
</table>

# Benchmark details

All benchmarks on the physical machines, against external database, for 2 minutes.
Npgsql used perfhacks branch, bec42649e324bd39331b33e30d6800d45a1818f8.

Machines are physical Intel Xeon E5-1650 @ 3.50Ghz, 6 physical cores, 12 threads. 32GB DDR4.

# Running the database-only tests

Linux JDBC:
```
1. ssh to aspnet@asp-perf-lin
2. If you need to build, cd to ~/roji/jdbc, the Dockerfile and benchmarking app are here.
3. docker run -it java
4. /JdbcPerfTest/out/production
5. java -cp /JdbcPerfTest/out/production/jdbc-perf-test:../../lib/HikariCP-2.7.6.jar:../../lib/slf4j-api-1.7.25.jar:../../lib/p
ostgresql-42.2.1.jar com.company.Main "jdbc:postgresql://10.0.0.103/hello_world?user=benchmarkdbuser&password=****" <threads> <seconds>
```
Linux ADO:
```
1. ssh to aspnet@asp-perf-lin
2. If you need to build, cd to ~/roji/ado, the Dockerfile and benchmarking app are here.
3. docker run -t roji-ado
4. cd /AdoPerfTest/ado-perf-test
5. dotnet run -c Release "Server=10.0.0.103;Database=hello_world;User Id=benchmarkdbuser;Password=*****;Maximum Pool Size=1024;NoResetOnClose=true" <threads> <seconds> <sync or async>
```

Linux web cmdline:
```
dotnet.exe run --server "http://asp-perf-lin:5001" --client "http://asp-perf-load:5002" --jobs ../Benchmarks/benchmarks.html.json -n DbFortunesRaw --database PostgreSql --webHost KestrelSockets --repository "https://github.com/roji/benchmarks@perfhacks" --duration 120 --clientThreads 256
```