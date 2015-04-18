## Setting up your dev machine

### Windows
* Install git for windows - https://msysgit.github.io/
* Install the Chef DK - https://downloads.chef.io/chef-dk/windows/#/
* Launchn Powershell as Administrator and run:
```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Confirm
(new-object Net.WebClient).DownloadString("http://psget.net/GetPsGet.ps1") | iex
Install-Module posh-git
```
* Edit your powershell profile: %homepath%\Documents\WindowsPowerShell\profile.ps1 (Create this path and file if it does not exist). Save the following into your profile:
```
$env:Path += ";$env:C:\Program Files\Sublime Text 3"
$env:Path += ";$env:USERPROFILE\.chefdk\gem\ruby\2.0.0\bin;c:\opscode\chefdk\embedded\bin"
$env:Path += ";$env:C:\Program Files (x86)\Git\cmd"
$env:GEM_ROOT = "c:\opscode\chefdk\embedded\lib\ruby\gems\2.0.0"
$env:GEM_HOME = "$env:USERPROFILE\.chefdk\gem\ruby\2.0.0"
$env:GEM_PATH = "$env:USERPROFILE\.chefdk\gem\ruby\2.0.0;C:\opscode\chefdk\embedded\lib\ruby\gems\2.0.0"
```



Sources:
ChefDK - https://docs.chef.io/install_dk.html
PsGet - http://psget.net/
posh-git - https://github.com/dahlbyk/posh-git