# Active-Directory-with-Windows-Server-2016-through-Oracle-Virtual-Box


Summary in Progess!


<h2> Operating Systems Used </h2>

- <b>Windows Server 2016</b>
- <b>Windows 10 Pro</b>
- <b>Windows 11 Pro</b>

<h2> Skills Learned </h2>

- <b>Active Directory Domain Systems</b> 
- <b>Virtulization</b>
- <b>DNS & DHCP</b>
- <b>Command Prompot</b>
- <b>Password Resets</b>
- <b>Adding Computers to Domains</b>

<h2> Learning walk-through:</h2>

Following Kevteck IT Support tutorial IT: Entry Level Helpdesk 
(Installing Virtualbox and Server 2016) New Techs Part 1

- Downloaded Oracle VirtualBox, a website i've seen before
- Downloaded 2016 iso from microsoft website
- Checked the unintended installation box
- Put in a password for it
- Put in 12 ram and 25 gbs
- I finally press start but I get an error, VT-x isn't enable in the 
bios

- I look up how to enable it in BIOS, try to use F10 and Esc, but it doesnt work
- I learn BIOS key is device unique. I try F1 F2 and Enter since this is Lenovo 
device, it doesn't work. Finally I follow a youtube short where I hold shift
durin the reset process and it works. I go into the system change and save
and exit. Then when it the power runs again I check task manager and VT-x
is enabled

PROBLEM FIXED!!!

- Next, run the thing, screen turns on and stuff, but then I get another error,
'Windows cannot find the Mircrosoft Software License Terms'
- Look up a youtube video on how to fix it
- Video says not to predownload BIOS in the settings and run without file
- Try, cannot find edit BIOS image in settings, run away, Oracle VM Manager
lets me chose, chose, IT RUNS

PROBLEM FIXED!!! (I don't understand why tho :/, youtube commenter said it
was caused by the ISO not getting fully properly mounted by the VM)

- Tutorial guy (KevTeck) said to change name because it makes it easier, I do that and
the VM. I get an issue that says "Oracle Vitualbox option ROM requires DDIM support
- I follow a tutorial and power off the machine. I go into the settings and refresh
the microsoft number or whatever
- I start the virutal machine again, reset it and the problem isn't there

- Now I setup active domain
- I go to server manager, click manage, After that, check the roles and features, and next
- Once I see active directory domain services, then spam nextm, than install
- Since I don't have a domain or forest, I create a forest and name it
- Creat a password, leave the rest alone and click next twice
- Add a bios name
- Then click next and let everything download
- once it reboots, server manager will appear again and look alittle bit different
- I finish this off by going to tools and clicking active directory and computers

- when right click computers and click find, if you put in guest theyre not gonna appear
- This is because they are in ususally in users, so it makes more sense to search
entire directory (incase their not in users)

- if you click on the domain name, then view, then advanced features, alot more things
will appear.
- This is useful because when you search for users and click their profile, in the 
top right called object, it will tell you where their file is located
- if the user is there, I would create a brand new account

- To enable the recycling bin, click the windows logo, go the adminstative tools folder
- Click active directory amdinstation center, then right click the domain, and enable
recycling bin
- This is helpful because it captures thing you deleted by accident

- To create a similar new user, right click a current user and click copy
- Set the account to whatever you need be
- This has the added benefit of not needing to manually add each Member In 

- CMD Prompt, type ipconfig
- Your IPv4 is your IP, if someone needs to remote in theyll use that
-ipconfig /all can tell you DHCP
- to edit something with a static IP you go to control panel, view network status and task,
change adapter and settings, internet, properties, IPV4, 
- the "net use" allows to see what drivers they have access to
- the "net user helpdesk /domain" allows to see information about a user

- Download windows 10 iso and run it in oracle vb and setup device
- run ipconfig on both devices
- go on the server 2016, search control panel, view network status and task, douple tap
eternet, double tap ipv4, circle use the following ip ddress and then config
static ip

Server Settings
ip: 10.1.10.2
Subnetmask: 255.0.0.0
Default Gateway: 10.1.10.1
DNS 2: 10.1.10.2
DNS 1: 10.1.10.1

Got a warning but I ignored it, changed server2016 network settings to host only

Testguy 1
Password123

Go to files, my pc, right click then manage, users and groups, users and groups,
admin, uncheck disable account, apply. (there is also change user account permission)
(down arrow means disabled) Remove older normal user

Sign into admin, go to settings, system, additional features, then you can add 
RSAT tools to use Active Directory without using Server Manager
(got active directory certificater services, ACDS and Lighet weight, HDCP,
group po.icy, DNS, remote desktop, server manager)

After reset, download remote monitor software, change IPv4 to something in network
(decided 10.1.10.3), ping to server to test connection, then go to windows 10
virtual machine devices network settings and change to host only. Ping should work now

Go to files, my pc, properites, scrool down t advance settings, click computer that change
bottom button. Click domain button, put in domain name (bluebeardomain.com), and sign
in, press okay! 

YOU JUST ADDED A COMPUTER TO A DOMAIN!!!

You can check by going to the server, users and computers, and pressing computers. Once
a computer is in a domain, any registered user accounts can sign in with username and 
password (example: helpdesk Password123!). The admin account will also exist 
seperately. 

To reset a password, go the users, pick a user, right click, and click reset password.

YOU JUST RESET A DOMAIN USER PASSWORD!!!

- Images in progess

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
