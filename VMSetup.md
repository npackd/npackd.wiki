# Introduction #

How to setup a VM for Npackd development (e.g. under Linux):

- Download and install VirtualBox from https://www.virtualbox.org/
- Choose "MSEdge on Win10 (x64) Stable 1809", "Virtual Box" on 
   https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/, 
   download the virtual machine disk image, unzip the file.
- Start "Oracle VM VirtualBox Manager"
   choose "File", "Import appliance..."
   navigate to "MSEdge-Win10.ova", use the default settings, press "Import"
   Edit the VM definition: "General", "Extended", 
- (optional) "System", "Main memory", set to 8192 MB, 
   "System", "Processor", set to 8 CPUs
   "Audio", "Extended", check "Audio output"
- VBoxManage clonehd --format VDI MSEdge\ -\ Win10-disk002.vmdk MSEdge\ -\ Win10-disk002.vdi
- resize the disk in VirtualBox to 100 GiB
- Start the VM. Password for IEUser is Passw0rd!, Change password. 
- (optional) Start netplwiz, disable password on login.
- (optional) change the desktop resolution to 1280x960
- (optional) Disable and enable bidirectional clipboard in VirtualBox under "Devices", "Common clipboard"
- (optional) Start "Region & language" settings, change the language, restart the VM
- Start Edge, navigate to www.npackd.org, download and install Npackd
- Start Npackd, add https://www.npackd.org/rep/recent-xml and 
   https://www.npackd.org/rep/zip?tag=unstable, 
   https://www.npackd.org/rep/zip?tag=libs to the list of repositories, 
   enable all ways to close a program, install NpackdCL
- Start cmd.exe as administrator
    ncl add -p windows10debloater -p qt-creator64 -p com.microsoft.ProcessExplorer -p org.7-zip.SevenZIP64 -p com.advancedinstaller.AdvancedInstallerFreeware
	ncl add -p astrogrep -p dbeaver64 -p drmemory -p firefox64 -p com.googlecode.gitextensions.GitExtensions -p kdiff3-64 -p com.lockhunter.LockHunter64 -p notepadpp64 -p com.nokia.QtCreator
	ncl add -p org.cmake.CMake -p quazip-dev-x86_64-w64_seh_posix_8.2-qt_5.12-static
-	Start PowerShell as administrator
	Set-ExecutionPolicy Unrestricted -Force
	Windows10DebloaterGUI.ps1
	Select all packages on the left
	Click "Remove selected Bloatware packages"
	Click "Remove extra packages besides the default Bloatware"
	Click "Disable telemetry"
	Click "Remove registry keys associated with Bloatware"
- Download MSYS2 64 bit from http://www.msys2.org/ and install into C:\msys64
- Start MSYS64
	pacman -Syu
	pacman -Su
	pacman -S mingw-w64-x86_64-toolchain
	pacman -S --noconfirm mingw-w64-x86_64-libtool mingw64/mingw-w64-x86_64-jasper mingw64/mingw-w64-x86_64-qt5-static mingw64/mingw-w64-x86_64-icu
- Start Git Extensions and configure "C:\Program Files\KDiff3_64_bit\kdiff3.exe" as diff and merge tool,
    tim.lebedkov@gmail.com as the email and tim-lebedkov as user name.
	Clone https://github.com/tim-lebedkov/npackd-cpp.git to C:\Users\IEUser\Documents\npackd-cpp
- Start Qt Creator as administrator, create Qt kit
	remove C:\Program Files\OpenSSH\bin; from the PATH environment variable in the project build settings
	set QUAZIP_ROOT CMake directory variable
	add -j 8 to the CMake build tool parameters
	File/Manage sessions/Reload session on startup
- (optional, if you want to profile Npackd with Very Sleepy)
    ncl add -p visual-studio-community -p very-sleepy -p cv2pdb
	start Visual Studio Installer, add C++ development and restart the computer
	
	
