
## Use .NET Core  when:

#### You have cross platform needs
#### You are targeting microservices
#### You are going to use Docker containers
#### You need side-by-side .NET versions per application

## Choose .NET Framework when:

#### You can't migrate to .NET core for some business / technical reason
#### You use third party library/service that doesn't support .NET Core
#### You use some technology that is not still available in .NET Core
#### Your app uses a platform that is not supported by .NET Core

## Why Choose .NET Core

#### Cross platform 
windows, Linux and mac-OS
#### Microservices 
Microservice architecture allows mix of technology across a service boundary. This technology mix enables a gradual embrace of .NET Core for new microservices that work with existing service/technology.
#### Containers
.NET Framework supports only Windows containers but .NET core supports Windows and Linux containers. .NET Core apps are light weight and small in image size when compared to .NET Framework

## Performance
.NET Core apps are slightly better in performance than .NET Frame

## Side by side Versioning
To install applications with dependencies on different versions of .NET, .NET Core supports side by side installation of different versions of .net core runtime on the same machine. This allows multiple apps/services to user its own version of .NET Core.
