# Setting up your dev machine

## Windows
### Initial Installs and config
* Install the Chef DK - https://downloads.chef.io/chef-dk/windows/#/
* Install git for windows - https://msysgit.github.io/
* Launch Powershell as Administrator and run:
```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Confirm
(new-object Net.WebClient).DownloadString("http://psget.net/GetPsGet.ps1") | iex
Install-Module posh-git
```
* Edit your powershell profile: `%homepath%\Documents\WindowsPowerShell\profile.ps1` (Create this path and file if it does not exist). Save the following into your profile:
```
$env:Path += ";$env:USERPROFILE\.chefdk\gem\ruby\2.0.0\bin;c:\opscode\chefdk\embedded\bin"
$env:Path += ";$env:C:\Program Files (x86)\Git\cmd"
$env:Path += ";" + (Get-Item "Env:ProgramFiles(x86)").Value + "\Git\bin"
$env:GEM_ROOT = "c:\opscode\chefdk\embedded\lib\ruby\gems\2.0.0"
$env:GEM_HOME = "$env:USERPROFILE\.chefdk\gem\ruby\2.0.0"
$env:GEM_PATH = "$env:USERPROFILE\.chefdk\gem\ruby\2.0.0;C:\opscode\chefdk\embedded\lib\ruby\gems\2.0.0"
```
* In non-admin powershell, run chef verify to confirm chefdk is installed correctly and the paths work as expected:
```
chef verify
```

### Configure Git
* Configure git:
```
git config --global user.name "YOUR_FIRST_LAST_NAME"
git config --glboal user.email "YOUR_EMAIL_ADDRESS"
```
* Now lets generate an SSH key. In Powershell, run this command:
```
 ssh-keygen.exe -t rsa -C "YOUR_EMAIL_ADDRESS" -f C:\Users\YOUR_USERNAME\.ssh\github_rsa
```
* Go to https://github.com/settings/ssh
* Click **Add Key** and paste your public key from `C:\Users\YOUR_USERNAME\.ssh\github_rsa.pub`
* Add the following ssh config so it knows which key to use. Edit `C:\Users\YOUR_USERNAME\.ssh\config`
```
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_rsa
```
* After this is saved, try cloning the git repo:
```
git clone git@github.com:HeroesAndSuch/chef_repo.git
```
* If it successfully clones, Git/Github is all setup!

### Setup Chef and Knife
* Go to https://chef.syndicate.pw/organizations/has and log in using the username/pass provided by Nate
* In the top right, click your name and select **My Profile**
* Change your password to something secure (preferable > 30 characters and random)
* Click **Reset Key** and then download the new key when prompted.
* Create  `~/.chef`
```
mkdir ~/.chef
```
* Create ~/.chef/knife.rb and save the following into the file:
```
log_level                :info
log_location             STDOUT
node_name                'YOUR_NAME_IN_CHEF'
client_key               'C:/Users/nate/.chef/YOUR_NAME_IN_CHEF.pem'
validation_client_name   'has-validator'
validation_key           'C:/Users/YOUR_USERNAME_HERE/.chef/has-validator.pem'
chef_server_url          'https://chef.syndicate.pw/organizations/has'
syntax_check_cache_path  'C:/Users/YOUR_USERNAME_HERE/.chef/syntax_check_cache'
cookbook_path [ 'C:/Users/YOUR_USERNAME_HERE/Documents/GitHub/chef_repo/cookbooks' ]
knife[:digital_ocean_access_token] = 'YOUR_KEY_GOES_HERE'
knife[:identity_file]              = 'C:\Users\YOUR_USERNAME_HERE\.chef\YOUR_SSH_KEY_HERE'
```

Sources:
ChefDK - https://docs.chef.io/install_dk.html
PsGet - http://psget.net/
posh-git - https://github.com/dahlbyk/posh-git