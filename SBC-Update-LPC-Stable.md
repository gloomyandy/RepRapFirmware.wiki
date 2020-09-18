## Updating a working SBC - LPC Specific - Stable Builds

### Automated Method

LPC User PCR has very kindly writted a script that can be used to update the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/LPC_DSF_update.sh
sudo chmod 755 LPC_DSF_update.sh
./LPC_DSF_update.sh
```

This does everything from the manual section below.  
Finally, update the firmware on your LPC board.

### Manual Method

SSH into your raspberry pi (or other SBC)

Run 

```
sudo apt update
sudo apt upgrade
```

This updates to the latest DSF.
Then

```
cd ~
rm -rf DuetSoftwareFramework/
```
This removes the previously cloned version of the modified framework.

Git Clone the LPC version of DSF

```
git clone https://github.com/gloomyandy/DuetSoftwareFramework.git
```

Then stop the DSC service

```
sudo systemctl stop duetcontrolserver
sudo systemctl stop duetwebserver
```

Then run

```
cd DuetSoftwareFramework/src/DuetControlServer
dotnet publish -r linux-arm -c Debug -o /opt/dsf/bin DuetControlServer.csproj
```

Now you have installed the LPC version of Duet Software Framework. 
Then we restart the service.

```
sudo systemctl start duetcontrolserver
sudo systemctl start duetwebserver
```

Finally, update the firmware on your LPC board