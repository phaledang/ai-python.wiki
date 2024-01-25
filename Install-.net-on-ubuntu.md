## Scripted install
### download
`wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh`

### Grant permission
chmod +x ./dotnet-install.sh

### Install
./dotnet-install.sh --version latest --runtime aspnetcore

The script defaults to installing the latest [long term support (LTS)](https://dotnet.microsoft.com/platform/support/policy/dotnet-core) SDK version, which is .NET 8. To install the latest release, which might not be an (LTS) version, use the --version latest parameter.


`./dotnet-install.sh --version latest`

#### To install .NET Runtime instead of the SDK, use the --runtime parameter.

<img width="484" alt="image" src="https://github.com/phaledang/ai-python/assets/22444241/319ad869-c117-47ce-8808-c65d4055cc4f">



`./dotnet-install.sh --version latest --runtime aspnetcore`
#### You can install a specific major version with the --channel parameter to indicate the specific version. The following command installs .NET 8.0 SDK.


./dotnet-install.sh --channel 8.0

`sudo snap install dotnet-sdk`

* For more information, see [dotnet-install scripts reference](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script).

* To enable .NET on the command line, see [Set environment variables system-wide](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual#set-environment-variables-system-wide).