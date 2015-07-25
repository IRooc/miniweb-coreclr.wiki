#Install environment
Follow basic installation from https://github.com/aspnet/Home repo

the in command line clone this repository
* git clone https://github.com/IRooc/miniweb-coreclr.git

##MAC/Linux
On Linux/Mac in beta 7 you have to restore using the mono branch to be faster, so from the root directory
* dnvm install latest -u -a mono
* dnu restore
* dnvm install latest -u -r coreclr -arch x64 -a core
* dnx test/TestWeb kestrel 

The dnu restore on the coreclr runtime seems to work but stalls or takes very long, if you break and restart multiple times (And I mean a lot of times) then it will work without the mono runtime. The mono path seems to work fine

##Windows
For windows just do:
* dnvm install latest -u -r coreclr -arch x64 -a core
* dnx test\TestWeb web

If you want to use Visual Studio 2015 you need to install the normal clr version as wel and for IIS Express the x86 version of coreclr so install these extra runtimes
* dnvm install latest -u
* dnvm install latest -u -r coreclr


