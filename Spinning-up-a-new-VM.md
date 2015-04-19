## Setting up a simple Ubuntu machine
Spinning up a new VM is pretty easy. Lets spin up an ubuntu 14.04 machine for fun.
**Note: All commands take place in a non-admin powershell unless otherwise called out.**

* So lets create a VM. The only thing we need to determine before starting is the ID # for your ssh key. To find that, run the following:
```
 knife digital_ocean sshkey list
```
* Make note of the ID # that matches your SSH key.
* Now lets create the VM:
```
 knife digital_ocean droplet create --server-name YOUR_SERVER_NAME_HERE \
                                    --image ubuntu-14-04-x64 \
                                    --location nyc3 \
                                    --size 512mb \
                                    --ssh-keys YOUR_SSH_ID_HERE \
```

## Customizing further

### List available base OS Images
* If you want a different OS, run this command to list all available OSes:
```
knife digital_ocean image list --public
```
* Make note of which image you want to use. We'll be using the **Slug** name when we create the VM

### List available regions
* If you want a different region. Run this command to list all available regions:
```
knife digital_ocean region list
```
* Once again, you will use the **Slug** to specify this when creating a VM

### List available instance sizes
* If you want a different sized VM, get a list of available sizes:
```
knife digital_ocean size list
```
* The **Slug** will again be used here. **Please do not use over 512mb unless you ask first! (Its $5/month for 512mb and significantly more for biggest instances)** 

Sources:
* https://github.com/rmoriz/knife-digital_ocean