Make sure VLANS are properly assigned as either trunk or access
> 
If error in router config use:
> 
Exit until you get to router# (type enable if you go to far)
> 
config t
> 
interface FastEthernet0/0.10
> 
no encapsulation dot1Q 10 native
> 
encapsulation dot1Q 10
> 
ip address 192.168.10.1 255.255.255.0
