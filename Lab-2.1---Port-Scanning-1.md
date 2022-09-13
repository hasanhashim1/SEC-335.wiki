# Deliverable 1.
```bash
sudo bash -c " echo > /dev/tcp/10.0.5.21/80 "
```

# Deliverable 2.
```bash
# ! / bin / bash
hostfile = $ 1
portfile = $ 2
echo " host , port "
        for host in $ ( cat $ hostfile ) ; do
           for port in $ ( cat $ portfile ) ; do
             timeout .1 bash -c " echo > / dev / tcp / $ host / $ port " 2 > / dev / null &
                 echo " Host : $ host Port : $ port "
          done                              
   done
```

# Deliverable 3.
/dev/tcp/thehostip/thetcpport is a built-in feature of bash that allows you to open a TCP connection to the host and port specified. Downloading files, scanning ports, and doing so many other things can be done by using it. Additionally, you can view host information.
https://www.linuxjournal.com/content/more-using-bashs-built-devtcp-file-tcpip

# Deliverable 4. 
```bash 
sudo nmap 10.0.5.31
```

# Deliverable 5.
```bash 
sudo nmap 10.0.5.31 -p 22
```

# Deliverable 7.
```bash 
sudo nmap -pn 10.0.5.31 -p 3389
```









