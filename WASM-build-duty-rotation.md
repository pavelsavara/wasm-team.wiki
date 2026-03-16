# How to

### Check new issues that need triage
- [untriaged wasm issues](https://github.com/dotnet/runtime/issues?q=is%3Aopen+is%3Aissue+sort%3Aupdated-desc+label%3Aarch-wasm+label%3Auntriaged)
- [untriaged browser issues](https://github.com/dotnet/runtime/issues?q=is%3Aopen%20is%3Aissue%20sort%3Aupdated-desc%20label%3Auntriaged%20label%3Aos-browser)
- [untriaged javascript issues](https://github.com/dotnet/runtime/issues?q=is%3Aopen%20is%3Aissue%20sort%3Aupdated-desc%20label%3Auntriaged%20label%3Aarea-System.Runtime.InteropServices.JavaScript)
- Try to guess which release it belongs to. If you don't know assign current.
- Assign them to specific team member. If you don't know, assign @lewing

### Performance

- [perf-autofiling-issues](https://github.com/dotnet/perf-autofiling-issues/issues?q=is%3Aissue%20state%3Aopen%20label%3Aarch-wasm%20sort%3Acreated-desc)

### Check Known Build Errors

- [Known Build Errors](https://github.com/dotnet/runtime/issues?q=is%3Aopen+is%3Aissue+sort%3Aupdated-desc+label%3Aarch-wasm+label%3A%22Known+Build+Error%22)
- [Helix Known Issues](https://helix.dot.net/BuildAnalysis/KnownIssues)
- [check pipeline on main branch](https://dev.azure.com/dnceng-public/public/_build?definitionId=129&branchFilter=331)
- if something is at 0 hits for more than a week, remove `blocking-clean-ci`
- if something is above 5 hits per day 
    - add `blocking-clean-ci`
    - investigate yourself briefly
    - **make sure assigned team member is on it (disable test, fix issue)**
- If it's timeout or deadlock, it may be not clear which specific test is causing it
   - create PR and add `<XunitShowProgress>true</XunitShowProgress>` so that we learn which test method is the cause
   - merge it if necessary
- If it's MT and it happens in speficic unit test method or class, create PR and disable it with active issue.
    - Keep the Known Build Error open to confirm mitigation in next few days
    - mark it with `diabled test` because of `[ActiveIssue]`
- Assign it to specific team member. If you don't know, assign yourself until end of your duty week
- If it was already assigned, check with assigned person about status

### Check for wasm failures which don't have issue yet

- Kusto queries to execute
    - how to get access: TODO how to join the right group
    - connect to Azure VPN using Azure VPN Client app. If you don't have it, download from: https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-entra-vpn-client-windows#download and connect to MSTF-AzVPN-Manual.
    - Navigate to https://dataexplorer.azure.com/clusters/engsrvprod/databases/engineeringdata
    - Example query to search for failures: https://gist.github.com/mkhamoyan/59ac16ff8f6191b7a7950fe4f4a9da36
      
- create new "Known issue" https://helix.dot.net/BuildAnalysis/CreateKnownIssues
    - set the filter to be as specific as possible, to not capture problems with different causes or on different targets
    - immediately triage it as described above
- you can use one-line regex `ErrorPattern: "something.*strange"`
- you can use multiple filters in and array `"ErrorMessage": ["first", "second"]`. The order must be the same as in log file.
- more details here https://github.com/dotnet/arcade/blob/main/Documentation/Projects/Build%20Analysis/KnownIssues.md

## Other links
[All wasm issues](https://github.com/dotnet/runtime/issues?q=is:issue%20is:open%20-label:os-android,os-maccatalyst,os-ios,os-tizen,os-tvos,arch-loongarch64,arch-riscv,arch-s390x%20label:os-wasi,os-browser,arch-wasm,area-system.runtime.interopservices.javascript,area-build-mono,area-workloads)
[All wasm PRs](https://github.com/dotnet/runtime/pulls?q=is%3Apr+is%3Aopen+-label%3Aos-android%2Cos-maccatalyst%2Cos-ios%2Cos-tizen%2Cos-tvos%2Carch-loongarch64%2Carch-riscv%2Carch-s390x+label%3Aos-wasi%2Cos-browser%2Carch-wasm%2Carea-system.runtime.interopservices.javascript%2Carea-build-mono%2Carea-workloads+)


