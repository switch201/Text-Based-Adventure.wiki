How to install, run, and publish the game on Debian 11.  

## Clone  

Clone the source code repository.  

## Install dependencies  

Install [dotnet](https://docs.microsoft.com/en-us/dotnet/core/install/linux-debian) using the following commands:  

First, add the Microsoft package signing key to your list of trusted keys and add the package repository.  

```bash
wget https://packages.microsoft.com/config/debian/11/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
```

Next, install the .NET SDK:  

```bash
sudo apt-get update; \
  sudo apt-get install -y apt-transport-https && \
  sudo apt-get update && \
  sudo apt-get install -y dotnet-sdk-6.0
```

This game currently requires the aspnetcore-runtime-3.1:  

```bash
sudo apt-get install -y aspnetcore-runtime-3.1
```

## Run the game  

```bash
dotnet run --project "Text Based Adventure.csproj"
```

Follow the on-screen directions. Type `help action` to get some help.  

## Publish  

You can use a tool such as [`dotnet-warp`](https://github.com/Hubert-Rybak/dotnet-warp) to pack this .NET Core project into a single executable file.  
