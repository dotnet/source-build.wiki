This page tracks the progress to zero prebuilts for the 5.0 RTM release.

The issue tracking this work is: <https://github.com/dotnet/source-build/issues/1745>

Last update: trimmed based on `dee899c` baseline. Based on PR CI (accuracy *may* be lower): https://dev.azure.com/dnceng/public/_build/results?buildId=897604&view=results

# Open

Id, Version | Category | Owner
-- | -- | --
Microsoft.AspNetCore.App.Ref,5.0.0 | 💥 SBRP (targeting pack) Blocked on [runtime issue 45183](https://github.com/dotnet/runtime/issues/45183) | dseefeld
Microsoft.AspNetCore.App.Ref,5.0.0-rc.1.20451.17 | 💥 SBRP (targeting pack) Blocked on [runtime issue 45183](https://github.com/dotnet/runtime/issues/45183) | dseefeld
Microsoft.Build.Traversal,2.1.1 | 🔜 text-only SBRP [#199](https://github.com/dotnet/source-build-reference-packages/pull/199) | dagood
Microsoft.DotNet.Common.ItemTemplates,1.0.2-beta3 | 🔜 (1.0.0-beta.20575.3) text-only SBRP [#201](https://github.com/dotnet/source-build-reference-packages/pull/201) | dagood
Microsoft.DotNet.Common.ItemTemplates,2.0.0-preview8.19373.1 | 🔜 (1.0.0-beta.20575.3) text-only SBRP [#201](https://github.com/dotnet/source-build-reference-packages/pull/201) | dagood
Microsoft.DotNet.Common.ItemTemplates,3.1.8 | 🔜 (1.0.0-beta.20575.3) text-only SBRP [#201](https://github.com/dotnet/source-build-reference-packages/pull/201) | dagood
Microsoft.DotNet.Web.ItemTemplates,5.0.0 | 🔜 (1.0.0-beta.20575.3) text-only SBRP [#201](https://github.com/dotnet/source-build-reference-packages/pull/201) | dagood
Microsoft.DotNet.Web.ProjectTemplates.5.0,5.0.0 | 🔜 (1.0.0-beta.20575.3) text-only SBRP [#201](https://github.com/dotnet/source-build-reference-packages/pull/201) | dagood
Microsoft.DotNet.Web.Spa.ProjectTemplates.5.0,5.0.0 | 🔜 (1.0.0-beta.20575.3) text-only SBRP [#201](https://github.com/dotnet/source-build-reference-packages/pull/201) | dagood
Microsoft.NETCore.App.Ref,5.0.0 | 💥 SBRP (targeting pack) Blocked on [runtime issue 45183](https://github.com/dotnet/runtime/issues/45183) | dseefeld
Microsoft.NETCore.Platforms,1.0.1 | 🔜 SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,1.1.1 | 🔜 SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.0.0 | 🔜 SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.1.2 | 🔜 SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.0.1 | 🔜 SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.1.3 | 🔜 SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.5.3 | 🔜 SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.6.5 | 🔜 SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.7.2 | 🔜 SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.8.1 | 🔜 SBRP - Text Only | crummel
System.ComponentModel.Annotations,4.7.0 | 🔜 SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dagood 
System.Security.Cryptography.Cng,4.7.0 | 🔜 SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dagood 
System.Security.Cryptography.Pkcs,4.7.0 | 🔜 SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dagood 
System.Security.Cryptography.Xml,4.7.0 | 🔜 SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dagood 
System.Windows.Extensions,4.7.0 | 🔜 SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dagood 

* 💥 blocked by upstream!
* 👉 not yet in SBRP tar.gz.
* 🔜 in SBRP tar.gz. Will be removed after uptake.