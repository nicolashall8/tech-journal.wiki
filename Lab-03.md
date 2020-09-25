# Linux Configuration

The goal for this lab was to become more familiar with using Linux. Specifically, the distribution CentOS. 

### Linux Commands Used: 
* _pwd_ - shows the present working directory
* _cd_ - change directory
     cd .. - move around directories
     cd ~ - moves to home directory
* ls - lists files in a directory 
     ls -l - shows a long list
     ls -la - shows hidden files in a directory
* man hier - manual page that shows each directory in the file hierarchy
* mkdir - create a directory
* sudo - grants temporary root privilege 
* groups - shows the groups the user is assigned to
* history | head -n 10 - shows last 10 commands used
* cat - opens a file in a directory

### How to add a DNS record
1. Go to Server Manager
2. Navigate to DNS Manager 
3. Navigate through the folders to Forward Lookup Zones\nicolas.local
4. Right click and select New Host(A or AAAA)
6. Once name and IP address is filled out make sure to check off "create PTR record" 
