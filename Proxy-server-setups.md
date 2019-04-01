# Proxy setup
Proactive Express uses standard Proxy functionality from .Net.

This configuration can be changed by adding a special config file in the folder of the service.
The default location of this file is "C:\Program Files\Qlik Proactive Express" and the name is "ProactiveExpress.exe.config"

 <pre>
&lt;configuration&gt;
  &lt;system.net&gt;
    &lt;defaultProxy enabled=&quot;true&quot; useDefaultCredentials=&quot;true&quot;&gt;
    &lt;/defaultProxy&gt;
  &lt;/system.net&gt;
&lt;/configuration&gt;
</pre>


For more information see:

https://docs.microsoft.com/en-us/dotnet/framework/network-programming/proxy-configuration
https://docs.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/network/system-net-element-network-settings