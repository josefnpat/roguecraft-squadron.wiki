1. Download setup-x86_64.exe 
2. Rename it to setup.exe
3. Copy code below into bat file named rcs_cygwin_setup.bat then double click the bat file to run installer.

```bat
@ECHO OFF
REM -- Automates cygwin installation
REM Download setup-x86_64.exe next to this bat file and name it setup.exe

SETLOCAL

REM -- Change to the directory of the executing batch file
CD %~dp0

REM -- Configure our paths
SET SITE=http://mirrors.kernel.org/sourceware/cygwin/
SET LOCALDIR=C:/cygwin_rcs_pkg
SET ROOTDIR=C:/cygwin_rcs

REM -- These are the packages we will install (in addition to the default packages)
SET PACKAGES=make,unzip,git,imagemagick,wget,zip,tar

REM -- Do it!
ECHO *** INSTALLING PACKAGES
setup -q -D -L -d -g -o -s %SITE% -l "%LOCALDIR%" -R "%ROOTDIR%" -C Base -P %PACKAGES%

REM -- Show what we did
ECHO.
ECHO.
ECHO cygwin installation updated
ECHO  - %PACKAGES%
ECHO.

ENDLOCAL

PAUSE
EXIT /B 0
```