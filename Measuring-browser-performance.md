# Blazor's team perf benchmark

 - [Power BI graph](https://msit.powerbi.com/groups/me/reports/10265790-7e2e-41d3-9388-86ab72be3fe9/ReportSection5ddef44dec0ed1074279?ctid=72f988bf-86f1-41af-91ab-2d7cd011db47&experience=power-bi&bookmarkGuid=ae101978-3449-44ff-a9d1-292adfcc1f35)
 - owned by Artak's team and Sebastien Ros
 - it's running twice a day
 - it will run 10 attempts and report best result
 - build flags
     - it is measuring default publishing
     - without workload
     - without AOT
     - default trimming - _which is what ?_
 - server
     - it's hosted on the same machine 
     - _as hosted blazor server?_
 - hot/cold
     - cache is disabled with `<BlazorCacheBootResources>false</BlazorCacheBootResources>`
     - the JS is probably cached
     - V8 JITed code is probably cached
 - chrome browser is updated roughly on monthly basis
    - _how could I check the browser version for historical data point ?_
    - _is it running headless ?_
 - OS is linux
    - _what version and what's the update schedule ?_
    - _how could I check the OS version for a historical data point ?_
    - _how could I check the HW used for a historical data point ?_
 - each data point is linked to specific git hash of the aspnetcore repo
    - _how could backtrack to SDK, workload and runtime versions for a historical data point ?_
 - benchmark code is at
    - [aspnetcore](https://github.com/dotnet/aspnetcore/tree/main/src/Components/benchmarkapps/Wasm.Performance)
    - [blazor-scenarios.yml](https://github.com/aspnet/Benchmarks/blob/main/build/blazor-scenarios.yml)

# Radek's runtime benchmark
 - [visualization tool](https://radekdoulik.github.io/WasmPerformanceMeasurements/) with [sources](https://github.com/radekdoulik/WasmPerformanceMeasurements/tree/main/PerformanceTool)
 - benchmark code is at
    - [browser-bench](https://github.com/dotnet/runtime/tree/main/src/mono/sample/wasm/browser-bench)
 - running on the array of OdroidN2+ SBCs (6 cores arm64, 4GB RAM)
 - runs cca 10 - 20 times a day
 - driven by the custom [scheduler](https://github.com/radekdoulik/bench-results/tree/main/Controller)
 - measurements [data](https://github.com/radekdoulik/WasmPerformanceMeasurements) stored on the github

# Micro benchmarks by the perf team

# Performance duty how to
 - @radekdoulik please fill in the details