This page tracks the progress to zero prebuilts for the 5.0 RTM release.

The issue tracking this work is: <https://github.com/dotnet/source-build/issues/1745>

Last update: `b5a7ad0ae` https://dev.azure.com/dnceng/internal/_build/results?buildId=865204&view=results

# Open

Id, Version | Category | Owner
-- | -- | --
MicroBuild.Core,0.3.0 |  text-only SBRP  |  crummel
Microsoft.AspNetCore.App.Ref,5.0.0-rc.1.20451.17 | SBRP (targeting pack)  |  
Microsoft.Bcl.AsyncInterfaces,1.1.1 | Cyclic between dotnet/roslyn and dotnet/runtime. Probably SBRP. 5.0 version ends up in product. | dagood
Microsoft.Build.Traversal,2.1.1 | SBRP https://github.com/dotnet/source-build-reference-packages/pull/172 | crummel
Microsoft.CodeAnalysis.CSharp.CodeStyle,3.8.0-3.20425.2 | Add CodeStyle to roslyn build | dseefeld  
Microsoft.CodeAnalysis.NetAnalyzers,5.0.0-rc1.20428.12 | [Add roslyn-analyzers repo](https://github.com/dotnet/source-build/issues/1745#issuecomment-714905955) | omajid
Microsoft.CodeAnalysis.VisualBasic.CodeStyle,3.8.0-3.20425.2 | Add CodeStyle to roslyn build | dseefeld  
Microsoft.CSharp,4.4.1 | Target net5.0 in `command-line-api` and remove packageref: now in sharedfx | dagood
Microsoft.Diagnostics.Tracing.EventSource.Redist,2.1.0 | [dotnet/runtime: libraries-packages](https://github.com/dotnet/source-build/issues/1844) | dagood
Microsoft.Docker.Sdk,1.1.0 | Text-only [#1813](https://github.com/dotnet/source-build/issues/1813) |  
Microsoft.DotNet.Common.ItemTemplates,1.0.2-beta3 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,2.0.0-preview8.19373.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,3.1.2 | text-only SBRP/version consolidation  |  crummel
microsoft.dotnet.templateLocator,5.0.100-rc.1.20421.19 | Cyclic between dotnet/templating and dotnet/sdk. Probably SBRP. | 
Microsoft.DotNet.Web.ItemTemplates,2.1.14 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,3.1.7 |  |  
Microsoft.DotNet.Web.ItemTemplates,5.0.0-rc.1.20451.17 |  |  
Microsoft.DotNet.Web.ProjectTemplates.2.1,2.1.14 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.3.0,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.3.1,3.1.7 |  |  
Microsoft.DotNet.Web.ProjectTemplates.5.0,5.0.0-rc.1.20451.17 |  |  
Microsoft.DotNet.Web.Spa.ProjectTemplates.2.1,2.1.14 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.3.0,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.3.1,3.1.7 |   |  
Microsoft.DotNet.Web.Spa.ProjectTemplates.5.0,5.0.0-rc.1.20451.17 |  |  
Microsoft.Extensions.Caching.Abstractions,3.1.2 |  | crummel
Microsoft.Extensions.Caching.Memory,3.1.2 |  | crummel
Microsoft.Extensions.Configuration,2.2.0 |  | crummel
Microsoft.Extensions.Configuration,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.Abstractions,2.2.0 |  | crummel
Microsoft.Extensions.Configuration.Abstractions,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.Binder,2.2.0 |  | crummel
Microsoft.Extensions.Configuration.Binder,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.CommandLine,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.EnvironmentVariables,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.FileExtensions,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.Ini,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.Json,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.UserSecrets,3.1.2 |  | crummel
Microsoft.Extensions.Configuration.Xml,3.1.2 |  | crummel
Microsoft.Extensions.DependencyInjection,2.2.0 |  | crummel
Microsoft.Extensions.DependencyInjection,3.1.2 |  | crummel
Microsoft.Extensions.DependencyInjection.Abstractions,2.2.0 |  | crummel
Microsoft.Extensions.DependencyInjection.Abstractions,3.1.2 |  | crummel
Microsoft.Extensions.DependencyModel,3.1.6 |  | crummel
Microsoft.Extensions.FileProviders.Abstractions,2.2.0 |  | crummel
Microsoft.Extensions.FileProviders.Abstractions,3.1.2 |  | crummel
Microsoft.Extensions.FileProviders.Composite,3.1.2 |  | crummel
Microsoft.Extensions.FileProviders.Physical,2.2.0 |  | crummel
Microsoft.Extensions.FileProviders.Physical,3.1.2 |  | crummel
Microsoft.Extensions.FileSystemGlobbing,2.2.0 |  | crummel
Microsoft.Extensions.FileSystemGlobbing,3.1.1 |  | crummel
Microsoft.Extensions.Hosting,2.2.0 | Cyclic between command-line-api and dotnet/runtime, dotnet/roslyn, but unsure if used |  
Microsoft.Extensions.Hosting,3.1.2 |  | crummel
Microsoft.Extensions.Hosting.Abstractions,2.2.0 |  | crummel
Microsoft.Extensions.Hosting.Abstractions,3.1.2 |  | crummel
Microsoft.Extensions.Http,3.1.2 |  | crummel
Microsoft.Extensions.Logging,2.2.0 |  | crummel
Microsoft.Extensions.Logging,3.1.2 |  | crummel
Microsoft.Extensions.Logging.Abstractions,2.2.0 |  | crummel
Microsoft.Extensions.Logging.Abstractions,3.1.2 |  | crummel
Microsoft.Extensions.Logging.Configuration,3.1.2 |  | crummel
Microsoft.Extensions.Logging.Console,3.1.2 |  | crummel
Microsoft.Extensions.Logging.Debug,3.1.2 |  | crummel
Microsoft.Extensions.Logging.EventLog,3.1.2 |  | crummel
Microsoft.Extensions.Logging.EventSource,3.1.2 |  | crummel
Microsoft.Extensions.Logging.TraceSource,3.1.2 |  | crummel
Microsoft.Extensions.Options,2.2.0 |  | crummel
Microsoft.Extensions.Options,3.1.2 |  | crummel
Microsoft.Extensions.Options.ConfigurationExtensions,3.1.2 |  | crummel
Microsoft.Extensions.Options.DataAnnotations,3.1.2 |  | crummel
Microsoft.Extensions.Primitives,2.2.0 |  | crummel
Microsoft.Extensions.Primitives,3.1.2 |  | crummel
Microsoft.IO.Redist,4.6.0 | [dotnet/runtime: libraries-packages](https://github.com/dotnet/source-build/issues/1844) | dagood
Microsoft.NET.Sdk.IL,5.0.0-preview.8.20359.4 | SBRP - Text Only |  
Microsoft.NETCore.App,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.App.Host.linux-x64,3.0.3 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.App.Host.linux-x64,3.1.7 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.App.Ref,5.0.0-rc.1.20451.14 | SBRP (targeting pack)  |  
Microsoft.NETCore.DotNetAppHost,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetAppHost,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetAppHost,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostPolicy,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostPolicy,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostPolicy,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostResolver,2.0.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostResolver,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.DotNetHostResolver,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
Microsoft.NETCore.Platforms,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,1.1.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.0.0 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.1.9 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,3.1.0 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.1.3 | SBRP - Text Only |  
Microsoft.NETCore.Targets,2.0.0 | SBRP - Text Only | crummel
Microsoft.NETFramework.ReferenceAssemblies,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies,1.0.0-preview.2 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net20,1.0.0-preview.2 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net40,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net45,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net46,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net461,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net462,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net47,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net472,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net48,1.0.0 | SBRP |  
Microsoft.Win32.Registry,4.6.0 | [dotnet/runtime: libraries-packages](https://github.com/dotnet/source-build/issues/1844) | dagood
Microsoft.Win32.Registry.AccessControl,4.6.0 | [dotnet/runtime: libraries-packages](https://github.com/dotnet/source-build/issues/1844) | dagood
Microsoft.Win32.SystemEvents,4.6.0 | [dotnet/runtime: libraries-packages](https://github.com/dotnet/source-build/issues/1844) | dagood
Microsoft.Win32.SystemEvents,4.7.0 | Should accept dotnet/runtime Microsoft.Win32.SystemEvents 5.0: included in SDK |  
Microsoft.XmlSerializer.Generator,2.1.0 | [dotnet/runtime: libraries-packages](https://github.com/dotnet/source-build/issues/1844) | dagood
Mono.Cecil,0.11.2 | https://github.com/dotnet/source-build/issues/1804 |  
NETStandard.Library,1.6.1 | SBRP (dotnet/standard removed from `master`) |  
NETStandard.Library,2.2.0-prerelease.19564.1 | SBRP (dotnet/standard removed from `master`) |  
NuGet.Common,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.Configuration,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.DependencyResolver.Core,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.Frameworks,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.LibraryModel,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.Packaging,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.Packaging.Core,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.ProjectModel,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.Protocol,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NuGet.Versioning,4.9.4 | https://github.com/dotnet/source-build/issues/1803 | dseefeld
NUnit3.DotNetNew.Template,1.5.3 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.6.5 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.7.2 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.8.1 | SBRP - Text Only | crummel
runtime.win-x64.Microsoft.NETCore.App,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
runtime.win-x64.Microsoft.NETCore.DotNetAppHost,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
runtime.win-x64.Microsoft.NETCore.DotNetHostPolicy,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
runtime.win-x64.Microsoft.NETCore.DotNetHostResolver,2.1.0 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
runtime.win-x86.Microsoft.NETCore.App,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
runtime.win-x86.Microsoft.NETCore.DotNetAppHost,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
runtime.win-x86.Microsoft.NETCore.DotNetHostPolicy,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
runtime.win-x86.Microsoft.NETCore.DotNetHostResolver,2.1.17 | [sbrp OR target net5.0](https://github.com/dotnet/source-build/pull/1834#issuecomment-717534009) |  
System.CodeDom,4.6.0 | SBRP | dseefeld
System.ComponentModel.Annotations,4.5.0 | Cyclic between command-line-api and dotnet/runtime, dotnet/roslyn, but unsure if used |  
System.ComponentModel.Annotations,4.6.0 | SBRP | dseefeld
System.ComponentModel.Annotations,4.7.0 | SBRP for dotnet/runtime libraries ref |  
System.ComponentModel.Composition,4.6.0 | SBRP | dseefeld
System.ComponentModel.Composition.Registration,4.6.0 | SBRP | dseefeld
System.Configuration.ConfigurationManager,4.6.0 | SBRP | dseefeld
System.Data.Odbc,4.6.0 | SBRP | dseefeld
System.Data.OleDb,4.6.0 | SBRP | dseefeld
System.Diagnostics.DiagnosticSource,4.6.0 | SBRP | dseefeld
System.Diagnostics.EventLog,4.6.0 | SBRP | dseefeld
System.Diagnostics.PerformanceCounter,4.6.0 | SBRP | dseefeld
System.DirectoryServices,4.6.0 | SBRP | dseefeld
System.DirectoryServices.AccountManagement,4.6.0 | SBRP | dseefeld
System.DirectoryServices.Protocols,4.6.0 | SBRP | dseefeld
System.Drawing.Common,4.7.0 |  |  
System.IO.FileSystem.AccessControl,4.6.0 | SBRP | dseefeld
System.IO.Packaging,4.6.0 | SBRP | dseefeld
System.IO.Pipelines,4.6.0 | SBRP | dseefeld
System.IO.Ports,4.6.0 | SBRP | dseefeld
System.Management,4.6.0 | SBRP | dseefeld
System.Net.Http.WinHttpHandler,4.6.0 | SBRP | dseefeld
System.Net.WebSockets.WebSocketProtocol,4.6.0 | SBRP | dseefeld
System.Numerics.Tensors,0.1.0 | SBRP | dseefeld
System.Reflection.Context,4.6.0 | SBRP | dseefeld
System.Reflection.MetadataLoadContext,4.6.0 | SBRP | dseefeld
System.Runtime.Caching,4.6.0 | SBRP | dseefeld
System.Runtime.CompilerServices.Unsafe,4.5.1 |  |  
System.Security.AccessControl,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Algorithms,4.3.1 | SBRP | dseefeld
System.Security.Cryptography.Cng,4.6.1 | SBRP | dseefeld
System.Security.Cryptography.Cng,4.7.0 |  |  
System.Security.Cryptography.Cng,5.0.0-preview.3.20214.6 |   |  
System.Security.Cryptography.OpenSsl,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Pkcs,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Pkcs,4.7.0 |  |  
System.Security.Cryptography.Pkcs,5.0.0-preview.3.20214.6 |   |  
System.Security.Cryptography.ProtectedData,4.4.0 | SBRP | dseefeld
System.Security.Cryptography.ProtectedData,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Xml,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Xml,4.7.0 |  |  
System.Security.Permissions,4.6.0 | SBRP | dseefeld
System.Security.Principal.Windows,4.6.0 | SBRP | dseefeld
System.ServiceModel.Syndication,4.6.0 | SBRP | dseefeld
System.ServiceProcess.ServiceController,4.6.0 | SBRP | dseefeld
System.Text.Encoding.CodePages,4.6.0 | SBRP | dseefeld
System.Threading.AccessControl,4.6.0 | SBRP | dseefeld
System.Threading.Channels,4.6.0 | SBRP | dseefeld
System.Threading.Tasks.Dataflow,4.10.0 | SBRP | dseefeld
System.Windows.Extensions,4.6.0 | SBRP | dseefeld
System.Windows.Extensions,4.7.0 |  |  
