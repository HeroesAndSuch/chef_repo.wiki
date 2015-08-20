# Setting up your dev machine
Here are the steps for getting a fresh machine setup from nothing to a full config for developing using Chef, Github and digital ocean.

## Windows
### Initial Installs and config
* Install the Chef DK - https://downloads.chef.io/chef-dk/windows/#/
* Install git for windows - https://msysgit.github.io/
 * Select "Use Git from the windows Command Prompt" when asked
 * Select the defaults for the other options
* Launch Powershell as Administrator and run:
```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Confirm
(new-object Net.WebClient).DownloadString("http://psget.net/GetPsGet.ps1") | iex
Install-Module posh-git
```
* Edit your powershell profile: `C:\Users\YOUR_USERNAME\Documents\WindowsPowerShell\profile.ps1` (Create this path and file if it does not exist). Save the following into your profile:
```
$env:Path += ";$env:USERPROFILE\.chefdk\gem\ruby\2.1.0\bin;c:\opscode\chefdk\embedded\bin"
$env:Path += ";$env:C:\Program Files (x86)\Git\cmd"
$env:Path += ";$env:C:\Program Files (x86)\Git\bin"
$env:GEM_ROOT = "c:\opscode\chefdk\embedded\lib\ruby\gems\2.1.0"
$env:GEM_HOME = "$env:USERPROFILE\.chefdk\gem\ruby\2.1.0"
$env:GEM_PATH = "$env:USERPROFILE\.chefdk\gem\ruby\2.1.0;C:\opscode\chefdk\embedded\lib\ruby\gems\2.1.0"
```
* In non-admin powershell, run chef verify to confirm chefdk is installed correctly and the paths work as expected:
```
chef verify
```

### Configure Git
* Configure git in a non-admin powershell:
```
git config --global user.name "YOUR_FIRST_LAST_NAME"
git config --glboal user.email "YOUR_EMAIL_ADDRESS"
```
* Now lets generate an SSH key for Git and another one for accessing VMs. In Powershell, run these commands:
```
 ssh-keygen.exe -t rsa -C "YOUR_EMAIL_ADDRESS" -f C:\Users\YOUR_USERNAME\.ssh\github_rsa
 ssh-keygen.exe -t rsa -C "YOUR_EMAIL_ADDRESS" -f C:\Users\YOUR_USERNAME\.ssh\digitalocean_rsa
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
* Place your USERNAME.pem file into ~/.chef, along with the has-validator.pem that Nate provided with the user account.

* Create ~/.chef/knife.rb and save the following into the file:
```
log_level                :info
log_location             STDOUT
node_name                'YOUR_USERNAME_IN_CHEF'
client_key               'C:/Users/YOUR_USERNAME_HERE/.chef/YOUR_USERNAME_IN_CHEF.pem'
validation_client_name   'has-validator'
validation_key           'C:/Users/YOUR_USERNAME_HERE/.chef/has-validator.pem'
chef_server_url          'https://chef.syndicate.pw/organizations/has'
syntax_check_cache_path  'C:/Users/YOUR_USERNAME_HERE/.chef/syntax_check_cache'
cookbook_path [ 'C:/Users/YOUR_USERNAME_HERE/Documents/GitHub/chef_repo/cookbooks' ]
```
* In a non-admin Powershell, get the SSL cert for the chef server so knife trusts it:
```
knife ssl fetch
```
* And confirm knife is working:
```
knife node list
```
* You should see a list of nodes that exist on the chef server (probably test01).

### Setup knife digital_ocean
* In Powershell, run:
```
chef gem install knife-digital_ocean
```
* Using the digital ocean key that Nate provides, configure knife by editing ~/.chef/knife.rb and adding the following lines:
```
knife[:digital_ocean_access_token] = 'YOUR_ACCESS_TOKEN_GOES_HERE'
knife[:identity_file]              = 'C:\Users\YOUR_USERNAME\.ssh\digitalocean_rsa'
```
* Test that it is working by running:
```
knife digital_ocean droplet list
```
* The above command should list all droplets that are on digital ocean

If everything above is setup and working well, you should now be ready to spin up nodes and writing chef code!

Sources:
* ChefDK - https://docs.chef.io/install_dk.html
* PsGet - http://psget.net/
* posh-git - https://github.com/dahlbyk/posh-git
* knife digital_ocean - https://github.com/rmoriz/knife-digital_ocean