## Assignment Objectives

* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform local tasks (change the IP, change the server name).  
* Connect to the new server FS01 from AD02 using RSAT and add File Services.

***

## Deliverable 5: How to map the S:\ drive to a the \\FS01\Sales file share

1. Open up Group Policy Management
2. Right-click on the domain to create a new GPO. Then right-click that GPO and select Edit
3. Go to User Configuration -> Preferences -> Windows Settings -> Drive Maps
4. Right-click and select New -> Mapped Drive
5. Fill out the name info and file path for the new drive
6. Go to common tab -> check off Item-level targeting -> Then click on Targeting...
7. Click New Item and select the security group
8. Select Apply and Ok
9. gpupdate is a command used to update policies in case they don't initially take effect