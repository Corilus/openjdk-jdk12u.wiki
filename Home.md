This fork was created to backport critical fixes from the openjdk 13 mainline development to the 12.x release line while in production use by Corilus. All this work is open-sourced.

Many thanks to the AdoptOpenJDK community for providing build scripts that are used in the procedure below.

## Branches
There are two branches:
1. master : in sync with upstream master
2. dev : contains commits from master up to the latest stable release and some extra commits such as backported fixes.

## Commiting fixes
Always fixes to the **dev** branch. When possible use the same commit message as the patch in upstream to: this should include the OpenJDK Jira ticket number.

# How to build on Windows

## Prerequisites
### Download a bootstrap JDK
Download the latest JDK 12 as the bootstrap JDK and save the zip somewhere (will be used during building).
https://jdk.java.net/12/

### Install Visual Studio 2017 Community Edition.
https://visualstudio.microsoft.com/vs/older-downloads/

- Select Windows Desktop Development
- Also install Windows Universal CRT SDK under Individual Components > Compilers

### Install CygWin
https://www.cygwin.com/ 

Pick the following additional packages to install. 
Versions are the latest at the time of writing and should therefor be considered a minimum.
- autoconf (13-1)
- git (2.21.0-1)
- make (4.2.1-2)
- unzip (6.0-17)
- wget (1.19.1-2)
- zip (3.0-12)
 
## Building

Open CygWin terminal

Prepare an openjdk build environment

```
mkdir /cygdrive/c/openjdk
cd /cygdrive/c/openjdk
```

Clone the build scripts
```bash
# Make sure autocrlf is off
git config --global core.autocrlf true
git clone https://github.com/AdoptOpenJDK/openjdk-build.git
cd openjdk-build
```

Extract the bootstrap jdk to C:\openjdk\jdk-12.0.1.

Launch a build in the cygwin terminal
```bash
./makejdk-any-platform.sh --no-adopt-patches --repository https://github.com/Corilus/openjdk-jdk12u --jdk-boot-dir /cygdrive/c/openjdk/jdk-12.0.1/
```

### Sign the binaries
Use the script below (save it to e.g. signCorilus.sh) to sign all exe and dll files with the Corilus code signing certificate.

```bash
#!/bin/bash
export SIGNING_CERTIFICATE="C:\openjdk\corilus-signing-certificate.pfx"
export SIGN_PASSWORD="TheVerySecretPassword"

echo "Signing Windows release"
signToolPath="/cygdrive/c/Program Files (x86)/Windows Kits/10/bin/10.0.17763.0/x64/signtool.exe"

# Sign .exe files
FILES=$(find workspace/build/src/build/windows-*/images/*-jre -type f -name '*.exe')
echo "$FILES" | while read -r f;
do
  echo "Signing ${f}"
  "$signToolPath" sign /f "${SIGNING_CERTIFICATE}" /p "$SIGN_PASSWORD" /fd SHA256 /t http://timestamp.verisign.com/scripts/timstamp.dll "$f";
done

# Sign .dll files
FILES=$(find workspace/build/src/build/windows-*/images/*-jre -type f -name '*.dll')
echo "$FILES" | while read -r f;
do
  "$signToolPath" sign /f "${SIGNING_CERTIFICATE}" /p "$SIGN_PASSWORD" /fd SHA256 /t http://timestamp.verisign.com/scripts/timstamp.dll "$f";
done
```
