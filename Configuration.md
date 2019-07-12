# Overview
The DNN Auth0 Provider requires changes to DNN source code along with configuration of your Auth0 account and the Auth0 Provider. While the changes and configuration are not difficult, failure to make the code change or to update the configuration appropriately will result in failed authentication.

# DNN Code Changes
## Default.aspx change
Asp.Net 4.5 added the ability to declare Async methods that would be called during the normal Page Lifecycle. To enable this feature, you need to add Async="true" to the page directive. In DNN there is basically a single ASP.Net page that exists. Except in a few special cases, all pages in DNN are virtual pages that don't have a physical file associated with them. This means that for a DNN module to use async methods, it needs to be placed on an Async page. A pull request was submitted in 2018 to make the appropriate change in DNN to support this feature. This pull request has been accepted and merged into the upcoming DNN 10.0 release. For versions prior to DNN 10 you need to modify the Default.aspx page directive as follows:

`<%@ Page Language="C#" AutoEventWireup="false" Inherits="DotNetNuke.Framework.DefaultPage" CodeFile="Default.aspx.cs" Async="true" %>`

## Web.config updates
All web.config updates should occur during the normal provider installation process. If you are getting errors authenticating through the provider check to ensure that the web.config changes were applied.

### Quirks Mode
Asp.Net 4.5 runs in a quirks mode by default which attempts to retain backwards compatibility with previous .Net versions. In order to take advantage of the new Async behavior you need to either turn off quirks mode by specifically running Asp.Net in .Net 4.5 mode.

`<httpRuntime targetFramework="4.5" />`

Unfortunately, DNN can throw an error in this mode since it doesn't include a ScriptResourceMapping for jQuery, so you may need to disable UnobtrusiveValidation mode:

`<add key="ValidationSettings:UnobtrusiveValidationMode" value="None" />`

The Auth0 Provider takes a different approach and leaves ASP.Net in quirks mode and just adds a setting to enable task friendly synchronization context that is required for Async methods in Asp.net

`<add key="aspnet:UseTaskFriendlySynchronizationContext" value="true" />`

Microsoft has a good blog post that explains the [ASP.Net 4.5 Quirks Mode](https://devblogs.microsoft.com/aspnet/all-about-httpruntime-targetframework/).

### JSON.Net Assembly Binding
DNN has been released with several different versions of JSON.Net since the original DNN 7.2.0 release. In order to function properly with the Auth0 client API, JSON.Net needs to be updated to at least 10.0.2.  To handle this the following assembly binding reference should be added to the web.config:

```
<dependentAssembly>
  <assemblyIdentity name="Newtonsoft.Json" publicKeyToken="30ad4fe6b2a6aeed" />
  <bindingRedirect oldVersion="0.0.0.0-10.0.0.0" newVersion="10.0.0.0" />
</dependentAssembly>
```