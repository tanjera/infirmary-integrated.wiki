## Steps for publishing a release
* Update version # in:
  * II Simulator properties: Package > General > "Package Version"
  * II Scenario Editor properties: Package > General > "Package Version"
  * Package, MacOS\Info.plist: CFBundleVersion and CFBundleShortVersionString
* Comment any testing/debugging shortcuts	
  * Git Commit; Git Push
* Run II Development Tools\Publishing Utility (can trigger through II Development Tools\Scripts\publishing-windows.bat)
  * Allow it to compile, package, and move all Releases for various platforms
  * On Windows machine: package and sign Windows package (.exe installer via NSIS)
* In Linux shell (e.g. Windows Subsystem for Linux)
  * Run II Development Tools\Scripts\publishing-linux.sh (sets file permissions, re-packs as .tar.gz, builds .deb)
  * Run II Development Tools\Scripts\publishing-osx.sh (sets file permissions, re-packs as .app)
* Create a Github Release
  * Upload all packages, including:
    * Windows: .zip, .exe
    * Linux: .deb, .tar.gz
    * OSX: .tar.gz
* Update II Server MySQL database
  * Version #
* Update infirmary-integrated.com's “Downloads” page
  * Update latest version #
  * Change link destination for all versions
  * Update SHA256 hashes (these two methods provide reliable hashes against each other)
    * Windows (PowerShell): Get-FileHash * | Format-List
    * Linux/Mac (Bash): sha256sum *
* Copy Github Release into a Wordpress post on infirmary-integrated.com

## Steps for updating repositories
### Apt repository (via shell access)
* `cd ~/infirmary-integrated.com/packages/apt-repo/pool/main`
* `wget` the new .deb file here
* `cd ~/infirmary-integrated.com/packages/apt-repo`
* `dpkg-scanpackages --arch amd64 pool/main/ > dists/bullseye/main/binary-amd64/Packages`
* `cat dists/bullseye/main/binary-amd64/Packages | gzip -9 > dists/bullseye/main/binary-amd64/Packages.gz`
* `cd ~/infirmary-integrated.com/packages/apt-repo/dists/bullseye/`
* `~/scripts/apt-release.sh > ./Release`
* `export GPG_TTY=$(tty)`
* `cat Release | gpg -abs --clearsign > InRelease`
