This page tracks the progress to zero prebuilts for the 5.0 RTM release.

The issue tracking this work is: <https://github.com/dotnet/source-build/issues/1745>

Last update: trimmed based on `be5787e` baseline. https://dev.azure.com/dnceng/internal/_build/results?buildId=894097&view=results

# Open

Id, Version | Category | Owner
-- | -- | --
Microsoft.AspNetCore.App.Ref,5.0.0 | SBRP (targeting pack) Blocked on [runtime issue 44646](https://github.com/dotnet/runtime/issues/44646) | dseefeld
Microsoft.AspNetCore.App.Ref,5.0.0-rc.1.20451.17 | SBRP (targeting pack) Blocked on [runtime issue 44646](https://github.com/dotnet/runtime/issues/44646) | dseefeld
Microsoft.Build.Traversal,2.1.1 | SBRP https://github.com/dotnet/source-build-reference-packages/pull/172 | crummel
Microsoft.Docker.Sdk,1.1.0 | Text-only [#1813](https://github.com/dotnet/source-build/issues/1813) SBRP[#192](https://github.com/dotnet/source-build-reference-packages/pull/192)(done) | dagood
Microsoft.DotNet.Common.ItemTemplates,1.0.2-beta3 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,2.0.0-preview8.19373.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,3.1.8 | text-only SBRP/version consolidation  |  crummel
microsoft.dotnet.templateLocator,5.0.100-rc.1.20421.19 | [Cyclic, ref-only.](https://github.com/dotnet/templating/issues/2651) SBRP[#194](https://github.com/dotnet/source-build-reference-packages/pull/194). | dagood
Microsoft.DotNet.Web.ItemTemplates,5.0.0 | text-only SBRP | crummel
Microsoft.DotNet.Web.ProjectTemplates.5.0,5.0.0 | text-only SBRP | crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.5.0,5.0.0 | text-only SBRP | crummel
Microsoft.NET.Sdk.IL,5.0.0-preview.8.20359.4 | SBRP - Text Only [SBRP#192 (done)](https://github.com/dotnet/source-build-reference-packages/pull/192) | dagood
Microsoft.NETCore.App.Host.linux-x64,3.0.3 | Remove, or net5.0 TFM [#1905](https://github.com/dotnet/source-build/issues/1905) | collab
Microsoft.NETCore.App.Host.linux-x64,3.1.7 | Remove, or net5.0 TFM [#1905](https://github.com/dotnet/source-build/issues/1905) | collab
Microsoft.NETCore.App.Ref,5.0.0 | SBRP (targeting pack) Blocked on [runtime issue 44646](https://github.com/dotnet/runtime/issues/44646) | dseefeld
Microsoft.NETCore.DotNetAppHost,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009): [SBRP#195](https://github.com/dotnet/source-build-reference-packages/pull/195) | dagood
Microsoft.NETCore.DotNetAppHost,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009): [SBRP#195](https://github.com/dotnet/source-build-reference-packages/pull/195) | dagood
Microsoft.NETCore.DotNetHostPolicy,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009): [SBRP#195](https://github.com/dotnet/source-build-reference-packages/pull/195) | dagood
Microsoft.NETCore.DotNetHostPolicy,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009): [SBRP#195](https://github.com/dotnet/source-build-reference-packages/pull/195) | dagood
Microsoft.NETCore.DotNetHostResolver,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009): [SBRP#195](https://github.com/dotnet/source-build-reference-packages/pull/195) | dagood
Microsoft.NETCore.DotNetHostResolver,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009): [SBRP#195](https://github.com/dotnet/source-build-reference-packages/pull/195) | dagood
Microsoft.NETCore.Platforms,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,1.1.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.0.0 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.1.2 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.1.3 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.5.3 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.6.5 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.7.2 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.8.1 | SBRP - Text Only | crummel
System.ComponentModel.Annotations,4.7.0 | SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dseefeld 
System.Security.Cryptography.Cng,4.7.0 | SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dseefeld 
System.Security.Cryptography.Pkcs,4.7.0 | SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dseefeld 
System.Security.Cryptography.Xml,4.7.0 | SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dseefeld 
System.Windows.Extensions,4.7.0 | SBRP [PR#193](https://github.com/dotnet/source-build-reference-packages/pull/193) | dseefeld 
