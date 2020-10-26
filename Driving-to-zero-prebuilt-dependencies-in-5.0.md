This page tracks the progress to zero prebuilts for the 5.0 RTM release.

The issue tracking this work is: <https://github.com/dotnet/source-build/issues/1745>


# Open

Id, Version | Category | Owner
-- | -- | --
Microsoft.AspNetCore.App.Ref,5.0.0-preview.8.20414.8 | SBRP (targeting pack)  |  
Microsoft.AspNetCore.App.Runtime.linux-musl-x64,5.0.0-preview.8.20414.8 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.AspNetCore.App.Runtime.win-x64,5.0.0-preview.8.20414.8 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.AspNetCore.App.Runtime.win-x86,5.0.0-preview.8.20414.8 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.CodeAnalysis.NetAnalyzers,3.3.0-beta1.20355.1 | [Add roslyn-analyzers repo](https://github.com/dotnet/source-build/issues/1745#issuecomment-714905955) |  
Microsoft.CodeAnalysis.NetAnalyzers,3.3.0-beta2.20360.2 | [Add roslyn-analyzers repo](https://github.com/dotnet/source-build/issues/1745#issuecomment-714905955) |  
Microsoft.CodeAnalysis.PublicApiAnalyzers,3.0.0 | [Patch PR 1810](https://github.com/dotnet/source-build/pull/1810) | tmds
Microsoft.Css.Parser,1.0.0-20200708.1 | [PR 1814](https://github.com/dotnet/source-build/pull/1814)  |  @omajid
Microsoft.Diagnostics.NETCore.Client,0.2.0-preview.20378.10 | [PR 1824](https://github.com/dotnet/source-build/pull/1824)  |  @omajid
Microsoft.Diagnostics.Tracing.EventSource.Redist,2.1.0 |   |  
Microsoft.Diagnostics.Tracing.TraceEvent,2.0.55 |   |  
Microsoft.DiaSymReader,1.3.0 | Add symreader repo [#1812](https://github.com/dotnet/source-build/issues/1812) | dagood
Microsoft.Docker.Sdk,1.1.0 | Text-only [#1813](https://github.com/dotnet/source-build/issues/1813) |  
Microsoft.IO.Redist,4.6.0 | dotnet/runtime: libraries-packages |  
Microsoft.NET.Sdk.IL,5.0.0-preview.8.20359.4 |   |  
Microsoft.NETCore.App,2.1.17 |   |  
Microsoft.NETCore.App.Host.linux-musl-x64,5.0.0-preview.8.20407.11 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.NETCore.App.Host.linux-x64,3.0.3 |   |  
Microsoft.NETCore.App.Host.linux-x64,3.1.7 |   |  
Microsoft.NETCore.App.Host.win-x64,5.0.0-preview.8.20407.11 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.NETCore.App.Host.win-x86,5.0.0-preview.8.20407.11 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.NETCore.App.Runtime.linux-musl-x64,5.0.0-preview.8.20407.11 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.NETCore.App.Runtime.win-x64,5.0.0-preview.8.20407.11 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.NETCore.App.Runtime.win-x86,5.0.0-preview.8.20407.11 | [5.0-rc1 patch](https://github.com/dseefeld/source-build/blob/updateRC1/patches/runtime/0023-Remove-RuntimeIdentifiers-tag-to-prevent-aspnet-pack.patch) | dseefeld
Microsoft.NETCore.CoreDisTools,1.0.1-prerelease-00005 | Done [PR 1822](https://github.com/dotnet/source-build/pull/1822) | tmds
Microsoft.NETCore.DotNetAppHost,2.0.0 |   |  
Microsoft.NETCore.DotNetAppHost,2.1.0 |   |  
Microsoft.NETCore.DotNetAppHost,2.1.17 |   |  
Microsoft.NETCore.DotNetHostPolicy,2.0.0 |   |  
Microsoft.NETCore.DotNetHostPolicy,2.1.0 |   |  
Microsoft.NETCore.DotNetHostPolicy,2.1.17 |   |  
Microsoft.NETCore.DotNetHostResolver,2.0.0 |   |  
Microsoft.NETCore.DotNetHostResolver,2.1.0 |   |  
Microsoft.NETCore.DotNetHostResolver,2.1.17 |   |  
Microsoft.Win32.Registry,4.6.0 | dotnet/runtime: libraries-packages |  
Microsoft.Win32.Registry.AccessControl,4.6.0 | dotnet/runtime: libraries-packages |  
Microsoft.Win32.SystemEvents,4.6.0 | dotnet/runtime: libraries-packages |  
Microsoft.XmlSerializer.Generator,2.1.0 | dotnet/runtime: libraries-packages |  
Mono.Cecil,0.11.2 | https://github.com/dotnet/source-build/issues/1804 |  
NETStandard.Library,1.6.0 |   |  
NETStandard.Library,1.6.1 |   |  
NuGet.Common,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.Configuration,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.DependencyResolver.Core,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.Frameworks,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.LibraryModel,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.Packaging,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.Packaging.Core,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.ProjectModel,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.Protocol,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
NuGet.Versioning,4.9.4 | https://github.com/dotnet/source-build/issues/1803 |  
RichCodeNav.EnvVarDump,0.1.1643-alpha | [Patch PR 1809](https://github.com/dotnet/source-build/pull/1809) | tmds
StyleCop.Analyzers,1.2.0-beta.164 | [Patch PR 1808](https://github.com/dotnet/source-build/pull/1808) | tmds
StyleCop.Analyzers.Unstable,1.2.0.164 | [Patch PR 1808](https://github.com/dotnet/source-build/pull/1808) | tmds
System.Security.Cryptography.Cng,5.0.0-preview.3.20214.6 |   |  
System.Security.Cryptography.Pkcs,5.0.0-preview.3.20214.6 |   |  

# Removed with SBRP work

Id, Version | Category | Owner
-- | -- | --
runtime.any.System.Collections,4.3.0 | removed with SBRP work |  
runtime.any.System.Diagnostics.Tools,4.3.0 | removed with SBRP work |  
runtime.any.System.Diagnostics.Tracing,4.3.0 | removed with SBRP work |  
runtime.any.System.Globalization,4.3.0 | removed with SBRP work |  
runtime.any.System.Globalization.Calendars,4.3.0 | removed with SBRP work |  
runtime.any.System.IO,4.3.0 | removed with SBRP work |  
runtime.any.System.Reflection,4.3.0 | removed with SBRP work |  
runtime.any.System.Reflection.Extensions,4.3.0 | removed with SBRP work |  
runtime.any.System.Reflection.Primitives,4.3.0 | removed with SBRP work |  
runtime.any.System.Resources.ResourceManager,4.3.0 | removed with SBRP work |  
runtime.any.System.Runtime,4.3.0 | removed with SBRP work |  
runtime.any.System.Runtime.Handles,4.3.0 | removed with SBRP work |  
runtime.any.System.Runtime.InteropServices,4.3.0 | removed with SBRP work |  
runtime.any.System.Text.Encoding,4.3.0 | removed with SBRP work |  
runtime.any.System.Text.Encoding.Extensions,4.3.0 | removed with SBRP work |  
runtime.any.System.Threading.Tasks,4.3.0 | removed with SBRP work |  
runtime.any.System.Threading.Timer,4.3.0 | removed with SBRP work |  
runtime.debian.8-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.fedora.23-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.fedora.24-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.native.System,4.3.0 | removed with SBRP work |  
runtime.native.System.Data.SqlClient.sni,4.3.0 | removed with SBRP work |  
runtime.native.System.Data.SqlClient.sni,4.6.0 | removed with SBRP work |  
runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.opensuse.13.2-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.opensuse.42.1-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.osx.10.10-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.rhel.7-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.ubuntu.14.04-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.ubuntu.16.04-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.ubuntu.16.10-x64.runtime.native.System.Security.Cryptography.OpenSsl,4.3.0 | removed with SBRP work |  
runtime.unix.Microsoft.Win32.Primitives,4.3.0 | removed with SBRP work |  
runtime.unix.System.Console,4.3.0 | removed with SBRP work |  
runtime.unix.System.Diagnostics.Debug,4.3.0 | removed with SBRP work |  
runtime.unix.System.IO.FileSystem,4.3.0 | removed with SBRP work |  
runtime.unix.System.Net.Primitives,4.3.0 | removed with SBRP work |  
runtime.unix.System.Net.Sockets,4.3.0 | removed with SBRP work |  
runtime.unix.System.Private.Uri,4.3.0 | removed with SBRP work |  
runtime.unix.System.Runtime.Extensions,4.3.0 | removed with SBRP work |  
runtime.win-arm64.runtime.native.System.Data.SqlClient.sni,4.4.0 | removed with SBRP work |  
runtime.win-x64.Microsoft.NETCore.App,2.1.0 | removed with SBRP work |  
runtime.win-x64.Microsoft.NETCore.CoreDisTools,1.0.1-prerelease-00005 | removed with SBRP work |  
runtime.win-x64.Microsoft.NETCore.DotNetAppHost,2.1.0 | removed with SBRP work |  
runtime.win-x64.Microsoft.NETCore.DotNetHostPolicy,2.1.0 | removed with SBRP work |  
runtime.win-x64.Microsoft.NETCore.DotNetHostResolver,2.1.0 | removed with SBRP work |  
runtime.win-x64.runtime.native.System.Data.SqlClient.sni,4.4.0 | removed with SBRP work |  
runtime.win-x86.Microsoft.NETCore.App,2.1.17 | removed with SBRP work |  
runtime.win-x86.Microsoft.NETCore.CoreDisTools,1.0.1-prerelease-00005 | removed with SBRP work |  
runtime.win-x86.Microsoft.NETCore.DotNetAppHost,2.1.17 | removed with SBRP work |  
runtime.win-x86.Microsoft.NETCore.DotNetHostPolicy,2.1.17 | removed with SBRP work |  
runtime.win-x86.Microsoft.NETCore.DotNetHostResolver,2.1.17 | removed with SBRP work |  
runtime.win-x86.runtime.native.System.Data.SqlClient.sni,4.4.0 | removed with SBRP work |  
runtime.win.Microsoft.Win32.Primitives,4.3.0 | removed with SBRP work |  
runtime.win.System.Console,4.3.0 | removed with SBRP work |  
runtime.win.System.Diagnostics.Debug,4.3.0 | removed with SBRP work |  
runtime.win.System.IO.FileSystem,4.3.0 | removed with SBRP work |  
runtime.win.System.Net.Primitives,4.3.0 | removed with SBRP work |  
runtime.win.System.Net.Sockets,4.3.0 | removed with SBRP work |  
runtime.win.System.Runtime.Extensions,4.3.0 | removed with SBRP work |  
runtime.win7-x64.runtime.native.System.Data.SqlClient.sni,4.3.0 | removed with SBRP work |  
runtime.win7-x86.runtime.native.System.Data.SqlClient.sni,4.3.0 | removed with SBRP work |  

# dseefeld + crummel

Id, Version | Category | Owner
-- | -- | --
Microsoft.NETFramework.ReferenceAssemblies,1.0.0-preview.2 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net40,1.0.0-preview.2 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net40,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net45,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net451,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net46,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net461,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net462,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net47,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net471,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.NETFramework.ReferenceAssemblies.net472,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.TargetingPack.NETFramework.v4.5,1.0.1 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.TargetingPack.NETFramework.v4.5.1,1.0.1 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.TargetingPack.NETFramework.v4.6,1.0.1 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.TargetingPack.NETFramework.v4.6.1,1.0.1 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.TargetingPack.NETFramework.v4.6.2,1.0.1 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.TargetingPack.NETFramework.v4.7,1.0.1 | SBRP / or consolidate versions | dseefeld/crummel
Microsoft.TargetingPack.NETFramework.v4.7.1,1.0.0 | SBRP / or consolidate versions | dseefeld/crummel

# dseefeld

Id, Version | Category | Owner
-- | -- | --
Microsoft.Extensions.Caching.Abstractions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Caching.Memory,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.Abstractions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.Binder,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.CommandLine,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.EnvironmentVariables,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.FileExtensions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.Ini,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.Json,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.UserSecrets,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Configuration.Xml,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.DependencyInjection,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.DependencyInjection.Abstractions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.DependencyModel,3.1.6 | Fixed in RC1 | dseefeld
Microsoft.Extensions.FileProviders.Abstractions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.FileProviders.Composite,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.FileProviders.Physical,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.FileSystemGlobbing,3.1.1 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Hosting,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Hosting.Abstractions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Http,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging.Abstractions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging.Configuration,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging.Console,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging.Debug,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging.EventLog,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging.EventSource,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Logging.TraceSource,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Options,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Options.ConfigurationExtensions,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Options.DataAnnotations,3.1.2 | Fixed in RC1 | dseefeld
Microsoft.Extensions.Primitives,3.1.2 | Fixed in RC1 | dseefeld
System.CodeDom,4.6.0 | SBRP | dseefeld
System.Collections.Immutable,1.6.0 | SBRP | dseefeld
System.Collections.Immutable,1.7.0 | SBRP | dseefeld
System.ComponentModel.Annotations,4.6.0 | SBRP | dseefeld
System.ComponentModel.Composition,4.6.0 | SBRP | dseefeld
System.ComponentModel.Composition.Registration,4.6.0 | SBRP | dseefeld
System.Configuration.ConfigurationManager,4.6.0 | SBRP | dseefeld
System.Data.Common,4.3.0 | SBRP | dseefeld
System.Data.Odbc,4.6.0 | SBRP | dseefeld
System.Data.OleDb,4.6.0 | SBRP | dseefeld
System.Data.SqlClient,4.3.0 | SBRP | dseefeld
System.Data.SqlClient,4.7.0 | SBRP | dseefeld
System.Diagnostics.Contracts,4.3.0 | SBRP | dseefeld
System.Diagnostics.DiagnosticSource,4.6.0 | SBRP | dseefeld
System.Diagnostics.EventLog,4.6.0 | SBRP | dseefeld
System.Diagnostics.PerformanceCounter,4.6.0 | SBRP | dseefeld
System.DirectoryServices,4.6.0 | SBRP | dseefeld
System.DirectoryServices.AccountManagement,4.6.0 | SBRP | dseefeld
System.DirectoryServices.Protocols,4.6.0 | SBRP | dseefeld
System.IO.FileSystem.AccessControl,4.6.0 | SBRP | dseefeld
System.IO.MemoryMappedFiles,4.3.0 | SBRP | dseefeld
System.IO.Packaging,4.6.0 | SBRP | dseefeld
System.IO.Pipelines,4.6.0 | SBRP | dseefeld
System.IO.Ports,4.6.0 | SBRP | dseefeld
System.IO.UnmanagedMemoryStream,4.3.0 | SBRP | dseefeld
System.Management,4.6.0 | SBRP | dseefeld
System.Net.Http.WinHttpHandler,4.6.0 | SBRP | dseefeld
System.Net.NameResolution,4.3.0 | SBRP | dseefeld
System.Net.WebSockets.WebSocketProtocol,4.6.0 | SBRP | dseefeld
System.Numerics.Tensors,0.1.0 | SBRP | dseefeld
System.Private.Uri,4.3.0 | SBRP | dseefeld
System.Reflection.Context,4.6.0 | SBRP | dseefeld
System.Reflection.Metadata,1.7.0 | SBRP | dseefeld
System.Reflection.Metadata,1.8.0 | SBRP | dseefeld
System.Reflection.MetadataLoadContext,4.6.0 | SBRP | dseefeld
System.Runtime.Caching,4.6.0 | SBRP | dseefeld
System.Runtime.WindowsRuntime,4.3.0 | SBRP | dseefeld
System.Runtime.WindowsRuntime.UI.Xaml,4.3.0 | SBRP | dseefeld
System.Security.AccessControl,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Algorithms,4.3.1 | SBRP | dseefeld
System.Security.Cryptography.Cng,4.6.1 | SBRP | dseefeld
System.Security.Cryptography.OpenSsl,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Pkcs,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.ProtectedData,4.4.0 | SBRP | dseefeld
System.Security.Cryptography.ProtectedData,4.6.0 | SBRP | dseefeld
System.Security.Cryptography.Xml,4.6.0 | SBRP | dseefeld
System.Security.Permissions,4.5.0 | SBRP | dseefeld
System.Security.Permissions,4.6.0 | SBRP | dseefeld
System.Security.Principal.Windows,4.6.0 | SBRP | dseefeld
System.ServiceModel.Syndication,4.6.0 | SBRP | dseefeld
System.ServiceProcess.ServiceController,4.6.0 | SBRP | dseefeld
System.Text.Encoding.CodePages,4.6.0 | SBRP | dseefeld
System.Threading.AccessControl,4.6.0 | SBRP | dseefeld
System.Threading.Channels,4.6.0 | SBRP | dseefeld
System.Threading.Tasks.Dataflow,4.10.0 | SBRP | dseefeld
System.Windows.Extensions,4.6.0 | SBRP | dseefeld

# crummel

Id, Version | Category | Owner
-- | -- | --
MicroBuild.Core,0.3.0 |  text-only SBRP  |  crummel
Microsoft.Build.Traversal,2.0.34 | text-only SBRP  | crummel  
Microsoft.DotNet.Common.ItemTemplates,1.0.2-beta3 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,2.0.0-preview8.19373.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Common.ItemTemplates,3.1.2 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Test.ProjectTemplates.2.1,1.0.2-beta4.20407.5 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Test.ProjectTemplates.3.0,1.0.2-beta4.20407.5 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Test.ProjectTemplates.3.1,1.0.2-beta4.20407.5 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Test.ProjectTemplates.5.0,1.0.2-beta4.20407.5 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,2.1.14 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,3.1.2 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ItemTemplates,5.0.0-preview.8.20414.8 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.2.1,2.1.14 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.3.0,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.3.1,3.1.2 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.ProjectTemplates.5.0,5.0.0-preview.8.20414.8 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.2.1,2.1.14 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.3.0,3.0.1 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.3.1,3.1.2 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Web.Spa.ProjectTemplates.5.0,5.0.0-preview.8.20414.8 | text-only SBRP/version consolidation  |  crummel
Microsoft.Dotnet.WinForms.ProjectTemplates,4.8.0-rc2.19462.10 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Wpf.ProjectTemplates,3.0.0 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Wpf.ProjectTemplates,3.1.2-servicing.20066.4 | text-only SBRP/version consolidation  |  crummel
Microsoft.DotNet.Wpf.ProjectTemplates,5.0.0-preview.8.20411.7 | text-only SBRP/version consolidation  |  crummel
Microsoft.NETCore.Platforms,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,1.1.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.0.0 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.1.2 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,2.1.9 | SBRP - Text Only | crummel
Microsoft.NETCore.Platforms,3.1.0 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,1.0.1 | SBRP - Text Only | crummel
Microsoft.NETCore.Targets,2.0.0 | SBRP - Text Only | crummel
NUnit,3.6.1 | #1772 | crummel
NUnit.ConsoleRunner,3.6.1 | #1772 | crummel
NUnit.Extension.NUnitV2ResultWriter,3.5.0 | #1772 | crummel
NUnit3.DotNetNew.Template,1.5.3 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.6.5 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.7.2 | SBRP - Text Only | crummel
NUnit3.DotNetNew.Template,1.8.1 | SBRP - Text Only | crummel
