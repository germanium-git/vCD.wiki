# Organization Network switchover 

The script vcd_orgnetswitchover.py enables you to switch the primary network connection to different Org Network. It may be helpful when a lot of VMs are to be migrated from an existing distributed port group based subnet to a VXLAN-defined subnet provided by the NSX network infrastructure.

## Example of use
The VM U-1 connected to the Org Network AAA-OLD-192.168.100.0m24 is to be switched over to AAA-192.168.100.0m24.The VM U-1 is defined within the vApp_01

![oled_nw](https://github.com/germanium-git/vCD/blob/master/examples/vApp_old_network.png)

The script firstly identifies the VMs connected to AAA-OLD-192.168.100.0m24, then adds the AAA-192.168.100.0m24 to the appropriate vApps and finally it switches the primary NICs to AAA-192.168.100.0m24 while keeping the current MAC and IP addresses.

![script_exe](https://github.com/germanium-git/vCD/blob/master/examples/vcd_orgnetswitchover.png)

The result carried out by script execution ie the primary NIC has been switched over to AAA-192.168.100.0m24

![new_nw](https://github.com/germanium-git/vCD/blob/master/examples/vApp_new_network.png)

