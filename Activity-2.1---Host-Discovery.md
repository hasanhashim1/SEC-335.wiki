
# Deliverable 2.
```bash
for ip in $ ( seq 2 50 ) ; do ping -c1 10.0.5 . $ ip & > / dev / null & echo 10.0.5 . $ ip >> Sweep.txt : done
```


# Deliverable 3.
```bash
fping -g 10.0.5.2 10.0.5.50 -a -q > sweep2.txt
```

# Deliverable 4.
```bash 
sudo nmap -sn 10.0.5.21
```
# Deliverable 5.
destination ports: 33877,80,443
Protocols: TCP and ICMP

In comparison with a normal ping or ether fping, this type of pinging provide more information.

# Deliverable 6.
```bash
sudo nmap -n - sn 10.0.5.2-50 - OG | awk ' / Up $ / { print $ 2 } ' >> sweep3.txt
```