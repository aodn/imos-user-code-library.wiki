A virtual machine (vm) is also available to test the IMOS user code library, without modifying your working environment. It can be run from any OS (Windows, MacOS, Linux). All the Python and R packages are already set up in the vm and ready to go.

The vm runs a Ubuntu 12.04 32bits version of unix, with a lightweight environment (xfce4) in order to be run even on older computers

#1 Getting started
## 1.1 Install Virtual Box
VirtualBox is a cross-platform virtualization application, needed to launch the IMOS user code library virtual machine

Please download the version related to your OS here:
[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

Download the IMOS user code library virtual machine:
[http://data.aodn.org.au/IMOS/public/eMII/demos/imos_user_code_library.ova](http://data.aodn.org.au/IMOS/public/eMII/demos/imos_user_code_library.ova)



## 1.2 Importing an Existing Virtual Machine into VirtualBox
Please refer to:
[http://docs.oracle.com/cd/E26217_01/E26796/html/qs-import-vm.html](http://docs.oracle.com/cd/E26217_01/E26796/html/qs-import-vm.html)

## 1.3 Login to the virtual machine
Start the virtual machine from Virtual Box
Once the virtual machine is imported on virtual box, you can login with the following credentials:

login : vagrant
password : vagrant

# 2 Running the IMOS examples
The IMOS user code library is accessible from the Desktop. 
(note that an internet connection is required)

## 2.1 Python Examples
To launch python examples, please go to
~/Desktop/IMOS_user_code_library/Python/demos

You can double click on any *.py script. This will launch iPython, and display a plot of the data requested


## 2.1 R Examples
To launch R examples:
Open a terminal window from the application menu (top left).

type :
```bash
cd ~/Desktop/IMOS_user_code_library/R/demos
R
```

```R
source('acorn.R')
```
