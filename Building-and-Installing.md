The majority of this code base was written 10 years ago.  Since then much experience has been gained, and many things about the project have been forgotten.  Because of this, I am documenting how to build this and get it running.  So far, I have gotten this to build on both Debian and Arch.

# Install Dependencies

## Debian

Install the .NET SDK and ASP.NET runtime.  These steps were taken from the Microsoft website and will likely change over time.  This is what I ran specifically on the day of writing this.

`wget https://packages.microsoft.com/config/debian/11/packages-microsoft-prod.deb -O packages-microsoft-prod.deb`
`sudo dpkg -i packages-microsoft-prod.deb`
`rm packages-microsoft-prod.deb`
`sudo apt-get update`
`sudo apt-get install dotnet-sdk-6.0`
`sudo apt-get install aspnetcore-runtime-6.0`

## Arch

Roughly the same as Debian.  Later when my laptop is charged I will take a look at my bash history and add it here.

# Building

## Debian & Arch

`cd gurutracker/gurumod`
`dotnet build`

# Installing

## Debian & Arch

`cd bin/Debug/net6.0`
`sudo ./gurumod --install`

