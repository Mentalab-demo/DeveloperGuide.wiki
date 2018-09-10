**Prerequisites for c++ code on windows:**
* Microsoft Visual Studio 2015 or highter.
* Boost C++ Libraries: http://www.boost.org.


**Steps to fulfill the pre-requisites on a Windows laptop:**
* Download the community version from here: https://visualstudio.microsoft.com/downloads/.
* Download the vcpkg manager from [here](https://github.com/Microsoft/vcpkg). It will install Boost libraries and its dependencies.
* Open Visual Basic Developed Command Prompt. Go to the vcpkg folder and perform the following steps:
  * Bootstrap-vcpkg.bat.
  * vcpkg install boost:x86-windows.
  * vcpkg integrate install.
  * vcpkg install boost-asio:x86-windows (May not needed actually. No harm in trying).
  * vcpkg install boost-endian:x86-windows (May not needed actually. No harm in trying).
* Please keep in mind that Microsoft Visual Studio offers 32 bit (x86) version. So, any 64 bit (x64) installation via vcpkg will not work. For more information, read [this](https://stackoverflow.com/questions/44360738/how-to-install-visual-studio-2017-64bit-version-explicitly).

