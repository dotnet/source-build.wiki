This page tracks the progress to zero prebuilts for the 5.0 RTM release.

The issue tracking this work is: <https://github.com/dotnet/source-build/issues/1745>

Last update: trimmed based on `3ab2fce` baseline.

# Open

Id, Version | Category | Owner
-- | -- | --
Humanizer.Core,2.2.0 | [Add Humanizer repo](https://github.com/dotnet/source-build/issues/1767) |  
Microsoft.AspNetCore.App.Ref,5.0.0 | SBRP (targeting pack) Blocked on [runtime issue 44646](https://github.com/dotnet/runtime/issues/44646) | dseefeld
Microsoft.AspNetCore.App.Ref,5.0.0-rc.1.20451.17 | SBRP (targeting pack) Blocked on [runtime issue 44646](https://github.com/dotnet/runtime/issues/44646) | dseefeld
Microsoft.AspNetCore.Components.WebAssembly.Templates,3.2.1 | SBRP |  
Microsoft.Build.Traversal,2.1.1 | SBRP https://github.com/dotnet/source-build-reference-packages/pull/172 | crummel
Microsoft.CodeAnalysis.Analyzers,3.0.0 | [Add roslyn-analyzers repo](https://github.com/dotnet/source-build/issues/1745#issuecomment-714905955) | omajid
Microsoft.CodeAnalysis.NetAnalyzers,5.0.0 | [Add roslyn-analyzers repo](https://github.com/dotnet/source-build/issues/1745#issuecomment-714905955) | omajid
Microsoft.Docker.Sdk,1.1.0 | Text-only [#1813](https://github.com/dotnet/source-build/issues/1813) |  
Microsoft.DotNet.Common.ItemTemplates,1.0.2-beta3 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,2.0.0-preview8.19373.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,3.1.8 | text-only SBRP/version consolidation  |  crummel
microsoft.dotnet.templateLocator,5.0.100-rc.1.20421.19 | [Cyclic, ref-only.](https://github.com/dotnet/templating/issues/2651) SBRP. | 
Microsoft.DotNet.Web.ItemTemplates,2.1.22 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,3.1.8 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,5.0.0 | text-only SBRP |  
Microsoft.DotNet.Web.ProjectTemplates.2.1,2.1.22 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.3.0,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.3.1,3.1.8 | text-only SBRP |  
Microsoft.DotNet.Web.ProjectTemplates.5.0,5.0.0 | text-only SBRP |  
Microsoft.DotNet.Web.Spa.ProjectTemplates.2.1,2.1.22 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.3.0,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.3.1,3.1.8 | text-only SBRP |  
Microsoft.DotNet.Web.Spa.ProjectTemplates.5.0,5.0.0 | text-only SBRP |  
Microsoft.NET.Sdk.IL,5.0.0-preview.8.20359.4 | SBRP - Text Only |  
Microsoft.NETCore.App.Host.linux-x64,3.0.3 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.App.Host.linux-x64,3.1.7 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.App.Ref,5.0.0 | SBRP (targeting pack) Blocked on [runtime issue 44646](https://github.com/dotnet/runtime/issues/44646) | dseefeld
Microsoft.NETCore.DotNetAppHost,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetAppHost,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostPolicy,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostPolicy,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostResolver,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostResolver,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.Platforms,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,1.1.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.0.0 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,3.1.0 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.1.3 | SBRP - Text Only |  
Microsoft.Win32.SystemEvents,4.7.0 | Should accept dotnet/runtime Microsoft.Win32.SystemEvents 5.0: included in SDK | dagood
NETStandard.Library,1.6.1 | SBRP [PR#188](https://github.com/dotnet/source-build-reference-packages/pull/188) | dseefeld
NETStandard.Library,2.2.0-prerelease.19564.1 | SBRP [PR#188](https://github.com/dotnet/source-build-reference-packages/pull/188) | dseefeld
NUnit3.DotNetNew.Template,1.5.3 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.6.5 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.7.2 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.8.1 | SBRP - Text Only | crummel
System.ComponentModel.Annotations,4.7.0 | SBRP for dotnet/runtime libraries ref | dseefeld
System.Drawing.Common,4.7.0 | SBRP [PR#187](https://github.com/dotnet/source-build-reference-packages/pull/187) | dseefeld 
System.Security.Cryptography.Cng,4.7.0 | SBRP | dseefeld
System.Security.Cryptography.Cng,5.0.0-preview.3.20214.6 | [Consolidate version](https://github.com/dotnet/source-build/pull/1828)  | tmds
System.Security.Cryptography.Pkcs,4.7.0 | SBRP | dseefeld
System.Security.Cryptography.Pkcs,5.0.0-preview.3.20214.6 | [Consolidate version](https://github.com/dotnet/source-build/pull/1828) | tmds
System.Security.Cryptography.Xml,4.7.0 | SBRP | dseefeld
System.Windows.Extensions,4.7.0 | SBRP [PR#187](https://github.com/dotnet/source-build-reference-packages/pull/187) | dseefeld 
