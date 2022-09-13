# Deliverable 1.
First I checked that Windows 10 and kali are connected to the same network.

# Deliverable 2. 
First I enabled the rdp on windows and then I used the following command to scan for rdp port:
`sudo nmap 10.0.17.151 -p 33891`

# Deliverable 3.
Here I installed remmina to test the rdp:
`sudo apt-get update`
`sudo apt-get install remmina`

# Deliverable 4. 
Here I used the option -sV in map to give us the version:
`sudo nmap 10.0.17.151 -sV -p 3389`

# Deliverable 5.
Here I added -A option to give us more information:
`sudo nmap 10.0.17.151 -A -p 3389`

# Deliverable 6.
Here I added ports from to:
`sudo nmap 10.0.17.151 -p 1-6000`
 
# Deliverable 7.
Here is the same as 6 but and opened more ports on windows.

# Deliverable 8.
Here I added the -sV option but I Used specific ports:
`sudo nmap 10.0.17.151 -sV -p 135,139,445,3389`

# Deliverable 9.
Here I added -A option:
`sudo nmap 10.0.17.151 -A -p 135,139,445,3389`



# reflection
This lab was easy I learned all of these stuff over the summer so there is nothing new to me.
