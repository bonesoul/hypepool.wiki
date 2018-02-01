### Running

- `cd hypepool\src\Tests\Hypepool.Benchmarks`
- `dotnet build --configuration Release`
- `cd bin\Release\netcoreapp2.0`
- `dotnet Hypepool.Benchmarks.dll`
- `Rscript BuildPlots.R`

### Rplotter error

`RPlotExporter couldn't find Rscript.exe in your PATH and no R_HOME environment variable is defined`

- Download R from https://cran.r-project.org/bin/
- Set PATH and R_HOME.