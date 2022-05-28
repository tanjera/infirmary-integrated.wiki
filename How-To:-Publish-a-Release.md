Steps for publishing a Release:

	- Update version # in:		
		- II Avalonia properties: 1) XML, should populate to 2) Package tab
		- Package, MacOS\deb-fs\DEBIAN\control: CFBundleVersion and CFBundleShortVersionString


	- Comment any testing/debugging shortcuts	
	- Git Commit; Git Push

	- Run II Development Tools\Publishing Utility (can trigger through II Development Tools\Scripts\publishing-windows.bat)
		- Allow it to compile, package, and move all Releases for various platforms
		- On Windows machine: package and sign Windows package (.exe installer via NSIS)

	- In Linux shell (e.g. Windows Subsystem for Linux)
		- Run II Development Tools\Scripts\publishing-linux.sh (sets file permissions, re-packs as .tar.gz, builds .deb)
		- Run II Development Tools\Scripts\publishing-osx.sh (sets file permissions, re-packs as .app)

	- Create a Github Release
		- Rename all packages to infirmary-integrated-x.y.z-platform
		- Upload all packages, including:
			- Windows: .zip, .exe
			- Linux: .deb, .tar.gz
			- OSX: .zip (.app.zip)

	- Update II Server MySQL database
	  - Version #
	  - Installer URL (use Github release link)
	  - Installer MD5 hash: https://emn178.github.io/online-tools/md5_checksum.html

	- Update infirmary-integrated.com's “Downloads” page
	  - Update latest version #
	  - Change link destination for all icons!
	  - Change link destination for text "click here to download"
	  - Update SHA256 hash (in PowerShell: Get-FileHash /etc/apt/sources.list | Format-List )
	- Copy Github Release into a Wordpress post on infirmary-integrated.com