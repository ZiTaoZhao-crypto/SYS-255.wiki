**9/3/2023 Lab 01.** In this lab we configured two VMs under the name fw01 and wks01. Which then we had to add a new user to the administrator. Then we configured and assigned WAN and LAN in order to use it later on. Which we used it to successfully ping champlain.edu. Then we used basic commands such as whoami, ipconfig /all to confirm that everything is configured properly. Finally we learned that for tracert, "/h" is used to set a certain amount of hops. 

**9/10/2023 Lab 02: DNS AND ADDS ROLE:**
In this lab, we have set up users and roles in ad01. We installed active directory domain services, which then created a new forest with local name and DRSM password which is used for recovery incase any thing goes out of hand. As we go through the lab, we used PowerShell to test commands and make sure everything is right such as the host name and computer name. We added PTRS which automatically goes into the reverse lookup zones. At the end we successfully welcomed to our domain. 

**Deeper Into DNS**
used Wireshark to understand what's really happening. We pinged 3 different cases and then fingered out the destination address, port, and protocol of the DNS traffic. TXT record means text. It allows the user to store text values inside the DNS
DNAME record it maps one domain to another 
SOA record puts and stores valuable data regarding a domain/zone such as email address of the administrator, last update date, and how long the server waits between refreshes. 

