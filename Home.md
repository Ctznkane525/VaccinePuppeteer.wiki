Welcome to the VaccinePuppeteer wiki!

This application is intended to scan and check for vaccine availability.  It currently supports:
1.  CVS - Checks for any availability in your state.
2.  Walgreens - Checks for availability based on your zip code.
3.  RiteAid - Checks for availability based on your zip code.

If a match is found, it makes a sound on the computer.  It can be setup to check every number of minutes where the number of minutes is in the configuration file.

It is written in .NET Core 3.1 and requires an appsettings.json file in the same file as the executable.  The appsettings.json is a file which can be modified as based on the user settings.

Usage:
1.  Download the ZIP file here - https://github.com/Ctznkane525/VaccinePuppeteer/archive/main.zip
2.  Unzip It
3.  Open the "bin\Debug\netcoreapp3.1" subfolder.
4.  Edit the appsettings.json file as needed based on your individual settings.
5.  Double-click the VaccinePuppeteer.exe file to start it.  The first time you run, there will be an initial delay as Puppeteer runtime is installed.


