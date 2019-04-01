# Proxy setup
Proactive Express uses standard Proxy functionality from .Net.

This configuration can be changed by adding a special config file in the folder of the service.
The default location of this file is "C:\Program Files\Qlik Proactive Express" and the name is "ProactiveExpress.exe.config"

 <system.net>  
 <defaultProxy>  
 <proxy usesystemdefault="false" />
 </defaultProxy>  
 </system.net>  



https://docs.microsoft.com/en-us/dotnet/framework/network-programming/proxy-configuration
https://docs.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/network/system-net-element-network-settings