[Vagrant](http://www.vagrantup.com/) is a tool that creates and manages configurable, reproducible, and portable work environments.

Vagrant is a developer tool that facilitates the creation of virtual environments for development. In Vagrant we can install and configure software on a virtual machine so we can pretend we're on the server on which the Web application will stay. The main advantage I find is that if we want to develop a Web application, do not have to configure anything on your computer and fill it with programs like Apache, Nginx, PHP, MySQL, and so on. Vagrant has "boxes" with operating systems to develop directly on them. If for example we want a virtual machine with LAMP or Node.js, we can download it and set it at a time to get everything done and get programming.

## Why do we use this?
Because it's easier to have a small virtual machine with all the required software in a single OS, than having to support multiple OS's with different stacks.

Besides, doing just `vagrant up` beats the hell out of spending 2+ hours installing and configuring a new environment for a two week project.

## Installing
Here's an overview of the steps required to install Vagrant. You can read more in the [Vagrant docs](http://docs.vagrantup.com/v2/), and we encourage you to do just that.

1. Get [VirtualBox](https://www.virtualbox.org).
2. [Install Vagrant](http://www.vagrantup.com/downloads.html).
3. Install [vagrant-vbguest](https://github.com/dotless-de/vagrant-vbguest). This is not entirely required, but this will prevent you from having trouble later on because of VirtualBox's Guest Additions version.
4. Install base boxes for our use. As of now, the only required one is `precise64`. You can install it by running:
```vagrant box add precise64 https://cloud-images.ubuntu.com/vagrant/trusty/current/trusty-server-cloudimg-amd64-vagrant-disk1.box```
5. Make sure you have an exports file for NFS based boxes `sudo touch /etc/exports`
6. Profit!

## Optional steps
These are not required, but will help you speed up your coding:

1. Add NFS Root permissions: With NFS you need to type your password _every time_ you `vagrant up`. To make sure you don't need to, add NFS privileges to your sudoers file as [specified here (look for the section called "Root privilege requirement") ](http://docs.vagrantup.com/v2/synced-folders/nfs.html)

## Troubleshooting
Please, document in this section any problems you had installing Vagrant and the solution. Please specify OS Version, Vagrant version and VirtualBox version.

  * Ubuntu 14.0*, if you got an error like "Timed out" after use `vagrant up` make sure you already have this configuration in your BIOS setup  
You could find it by  "Virtualization Technology"  
![](http://escueladigital.pe/sites/__escueladigital/files/styles/large/public/imagenes/posts/capa-0.jpg?itok=9JChlLHC)
  * If Vagrant stopped working after removing one of the projects run: `vagrant global-status --prune`. This will remove invalid entries from the global index.

## Configuration

The VirtualBox provider exposes some additional configuration options that allow you to more finely control your VirtualBox-powered Vagrant environments.[Configuration](https://www.vagrantup.com/docs/virtualbox/configuration.html)

Indispensable consider, some convenience shortcuts for memory and CPU settings.
```ruby
config.vm.provider "virtualbox" do |v|
  v.memory = 1024
  v.cpus = 1
end
```