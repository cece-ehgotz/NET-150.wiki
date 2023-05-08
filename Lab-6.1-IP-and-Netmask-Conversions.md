In this lab I learned how to do IP conversions and and netmask conversions. As well as identifying the CIDR slash and the network address, first usable, last usable, and broadcast.
> 
For google sheets: 
> 
Binary conversions- =dec2bin(___,8)
> 
Total Hosts- =2^(32 - (RIGHT(___,2)))
> 
Useful Hosts- =___ - 2
> 
Binary Representations- =concat(rept("1",(RIGHT(___,2))),rept("0",32-(RIGHT(___,2)))) 
> 
Example of Network with starting address of 192.25.10.0/24
> 
Network         | Network Address | First Usable | Last Usable   | Broadcast
> 
Foster 30 Hosts | 192.25.10.0     | 192.25.10.1  | 192.25.10.30  | 192.25.10.31
> 
Joyce 20 Hosts  | 192.25.10.32    | 192.25.10.33 | 192.25.10.62  | 192.25.10.63
> 
Skiff 30 Hosts  | 192.25.10.64    | 192.25.10.65 | 192.25.10.94  | 192.25.10.95
> 
Foster to Skiff2| 192.25.10.96    | 192.25.10.97 | 192.25.10.126 | 192.25.10.127
> 
Joyce to Skiff 2| 192.25.10.128   | 192.25.10.129| 192.25.10.158 | 192.25.10.159
 