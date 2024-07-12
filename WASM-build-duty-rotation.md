# How to

### Check new issues that need triage
- [untriaged wasm issues](https://github.com/dotnet/runtime/issues?q=is%3Aopen+is%3Aissue+sort%3Aupdated-desc+label%3Aarch-wasm+label%3Auntriaged)
- Try to guess which release it belongs to. If you don't know assign current.
- Assign them to specific team member. If you don't know, assign @lewing

### Check Known Build Errors

- [Known Build Errors](https://github.com/dotnet/runtime/issues?q=is%3Aopen+is%3Aissue+sort%3Aupdated-desc+label%3Aarch-wasm+label%3A%22Known+Build+Error%22)
- if something is at 0 hits for more than a week, remove `blocking-clean-ci`
- if something is above 5 hits per day 
    - add `blocking-clean-ci`
    - add it to [Current drama](Current-drama) below
    - investigate yourself briefly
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
    - Navigate to https://dataexplorer.azure.com/clusters/engsrvprod/databases/engineeringdata
    - Example query to search for failures: https://gist.github.com/mkhamoyan/59ac16ff8f6191b7a7950fe4f4a9da36
      
- create new "Known issue" https://helix.dot.net/BuildAnalysis/CreateKnownIssues
    - set the filter to be as specific as possible, to not capture problems with different causes or on different targets
    - immediately triage it as described above
- you can use one-line regex `ErrorPattern: "something.*strange"`
- you can use multiple filters in and array `"ErrorMessage": ["first", "second"]`. The order must be the same as in log file.
- more details here https://github.com/dotnet/arcade/blob/main/Documentation/Projects/Build%20Analysis/KnownIssues.md

## Other links
[All wasm issues](https://github.com/dotnet/runtime/issues?q=is%3Aopen+is%3Aissue+sort%3Aupdated-desc+label%3Aarch-wasm)
[All wasm PRs](https://github.com/dotnet/runtime/pulls?q=is%3Apr+sort%3Aupdated-desc+is%3Aopen+label%3Aarch-wasm)

# Current drama - owner @maraf 😈
- https://github.com/dotnet/runtime/issues/102040 being tested in https://github.com/dotnet/runtime/pull/104734
- https://github.com/dotnet/runtime/issues/104737 fixed by https://github.com/dotnet/runtime/pull/104751
- https://github.com/dotnet/runtime/issues/103524 improved by https://github.com/dotnet/runtime/pull/104539/files and https://github.com/dotnet/runtime/pull/104615/files. It probably needs bit more.
- https://github.com/dotnet/runtime/issues/103520 it's not clear what we need to do. Shall we `"BuildRetry": true`
- https://github.com/dotnet/runtime/issues/102749 improved by https://github.com/dotnet/runtime/pull/104615 which will change the the message. Hope I updated the filter just right.
