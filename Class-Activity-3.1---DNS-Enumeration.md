In this Activity, I learned a lot. some stuff that I learned are:
* How to transfer zones.
* I learned more about Nmap commands. I learned how to scan using TCP and UDP in one line.
* Finding a DNS server by using this commands `sudo nmap 10.0.5.0/24 -Pn -p 53 --open -oG dns-servers2.txt`
* reverse lookup using NMAP: `sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep ".org" | cut -d " " -f 5,6  
`
* Commands for zone transfer: `dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt` `dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt`