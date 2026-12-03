<h1>Overview: Lab 4 Windows 11, Join Machine to Domain, Server Manager</h1>

This section of the lab document the process of **joining a Windows 11 PC to a domain**.
 

<h2>Objectives</h2>

The project covers the steps for configuring a Windows 11 PC to be part of an Active Directory domain, and leveraging Server Manager to manage server roles and features within the domain.

<h2>Documentation</h2>

We will install Windows 11 for a local account and join it to our domain (Harrache.com). 
To achieve this, we will create a separate virtual machine for the Windows 11 installation. 


Lets start with downloading the Windows 11 Installation Media Tool from the official Microsoft website: [Windows 11 Installation Media Tool](https://www.microsoft.com/en-us/software-download/windows11).

1. <p align="center">
   <img src="media-lab4/1.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Open the media tool installer and click 'Accept.' Next, select 'Create installation media (USB flash drive, DVD, or ISO file) for another PC.' Save the download to your 'Downloads' folder, and you should be able to access it from the VirtualBox ISO.

2. <p align="center">
   <img src="media-lab4/2.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Next, lets open VirtualBox and create a new virtual machine. Click on **New** in the top-left corner, then select New.

3. <p align="center">
   <img src="media-lab4/3.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Name the virtual machine "Win11". 
For the ISO image, navigate to the Downloads folder, click the dropdown icon, select "Other," and choose the "Windows" ISO file.

4. <p align="center">
   <img src="media-lab4/4.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Click Finish and start the machine by pressing Start. On the Windows Setup screen, click Next, then Install Now.

5. <p align="center">
   <img src="media-lab4/5.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Make sure to select "Windows 11 Pro," check the box to accept the license terms, and click Next.

6. <p align="center">
   <img src="media-lab4/6.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Select "Custom: Install Windows only," then click Next to begin the installation of Windows 11.
After the instalation, Select **Personal use**.

7. <p align="center">
   <img src="media-lab4/7.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Enter "User" as the name, skip the password creation, and click Next.


8. <p align="center">
   <img src="media-lab4/8.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Now we should have our Windows 11 ready.

9. <p align="center">
   <img src="media-lab4/9.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


For best practice in a lab environment, we’ll configure static IP addresses for both virtual machines. This ensures consistent network communication and allows us to successfully connect the Windows 11 machine to the domain, enabling seamless interaction between the two virtual machines. 

Lets start with opening Windows Server 2022 virtual machine. Open the Control Panel and go to View network status and tasks → Change adapter settings. Right-click the network connection (Ethernet) and select Properties to begin configuring the network settings.

10. <p align="center">
   <img src="media-lab4/10.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

11. <p align="center">
   <img src="media-lab4/11.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

12. <p align="center">
   <img src="media-lab4/12.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Double-click on Internet Protocol Version 4 (TCP/IPv4).

13. <p align="center">
   <img src="media-lab4/13.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Select Use the following IP address, then configure the static IP address as follows:

IP Address: 10.1.10.2
Subnet Mask: 255.0.0.0
Default Gateway: 10.1.10.1
Preferred DNS: 10.1.10.2
Alternate DNS: 10.1.10.1
Click OK to save the settings.

14. <p align="center">
   <img src="media-lab4/14.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Next, modify the network settings on the virtual machine by selecting Devices at the top, then choose Network and go to Network Settings.

15. <p align="center">
   <img src="media-lab4/15.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Now, change Attached to: NAT to Host-only Adapter.

16. <p align="center">
   <img src="media-lab4/16.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

You can check the new ip configuration using CMD with the **ipconfig**

17. <p align="center">
   <img src="media-lab4/17.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

<h3>Documentation</h3>

Now lets switch to our windows 11 VM

Change the Network settings to Bridge Adapter

18. <p align="center">
   <img src="media-lab4/18.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Open **Computer Management**, expend **Local Users and Groups**, **Users**, right click and click on **New User...**

19. <p align="center">
   <img src="media-lab4/19.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Create your User

20. <p align="center">
   <img src="media-lab4/20.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

21. <p align="center">
   <img src="media-lab4/21.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Access **File Explorer** and right click on **This PC** 

22. <p align="center">
   <img src="media-lab4/22.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Click on **Rename this PC** and choose a name you like i choosed **Desktop01**

23. <p align="center">
   <img src="media-lab4/23.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Change the network setting of the Windows 11 VM to **Host-only Adapter**

24. <p align="center">
   <img src="media-lab4/24.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

In the same Win11 VM access **Network Connections**, right click on **Ethernet** and select **Proprties** and double click on **IPv4**

25. <p align="center">
   <img src="media-lab4/25.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Select Use the following IP address, then configure the static IP address as follows:

IP Address: 10.1.10.3
Subnet Mask: 255.0.0.0
Default Gateway: 10.1.10.1
Preferred DNS: 10.1.10.2
Alternate DNS: 10.1.10.1
Click OK to save the settings.

26. <p align="center">
   <img src="media-lab4/26.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

You can check the new ip configuration using CMD with the **ipconfig**

27. <p align="center">
   <img src="media-lab4/27.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now lets ping our domain controller by pinging our domaine using **ping Harrache.com**

28. <p align="center">
   <img src="media-lab4/28.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now that we can ping the Windows Server 2022 machine, we can finally join our Windows 11 machine to the Harrache.com domain. 
First, open File Explorer, right-click on This PC, and select Properties. Then, click on **Domain or workgroup**, followed by Change. Under Domain, type Harrache.com.

29. <p align="center">
   <img src="media-lab4/29.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Put the Win server 2022 username and password

30. <p align="center">
   <img src="media-lab4/30.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

31. <p align="center">
   <img src="media-lab4/31.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

To verify that Desktop1 has been successfully added to the Harrache.com domain, open Active Directory Users and Computers on the Windows Server 2022 machine. Select Computers, and you should see DESKTOP01 listed as part of the domain.

32. <p align="center">
   <img src="media-lab4/32.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Now lets log in using **Leonel Messi** user that we created in our **AD**

33. <p align="center">
   <img src="media-lab4/33.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Switch Back to Win11 VM, click on **Other user**, and put **leonel meessi** credentials .

34. <p align="center">
   <img src="media-lab4/34.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

35. <p align="center">
   <img src="media-lab4/35.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Congratulations! We have successfully set up Windows 11 qnd joined the PC to our domain **Harrache.com**

 [Next Lab 5 : Group Policy, Account password policy, Account locked]()
