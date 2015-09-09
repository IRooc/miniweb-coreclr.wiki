#Install environment
Follow basic installation from https://github.com/aspnet/Home repo

the in command line clone this repository
* git clone https://github.com/IRooc/miniweb-coreclr.git
* cd miniweb-coreclr

##MAC/Linux
On Linux/Mac in beta 7 you can restore from coreclr dnx so in the project folder:
* dnvm install latest -r coreclr
* dnu restore
* dnx -p test/TestWeb/ kestrel 

Currently on mac and linux, embedded files larger than 4k are not supported https://github.com/aspnet/dnx/issues/2661. The easiest way to use the edit functionality on these platforms is to add a link in the test/TestWeb/wwwroot folder ```ln -s ../../../src/MiniWeb.Core/Resources/miniweb-resource``` this way the files will be handled by the static file handler


##Windows
For windows just do:
* dnvm install latest -u -r coreclr
* dnx -p test\TestWeb\ web

If you want to use Visual Studio 2015 you need to install the normal clr version as wel and for IIS Express the x86 version of coreclr so install these extra runtimes
* dnvm install latest -u
* dnvm install latest -u -arch x64
* dnvm install latest -u -r coreclr -arch x86


