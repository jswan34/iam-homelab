# IAM Homelab - Using Microsoft Active Directory and Entra ID

## Table of Contents
* [Short & Sweet](#short-and-sweet)
* [Security Landscape](#security-landscape)
* [The 4 Pillars](#the-4-pillars)
* [Setup](#setup)
* [Active Directory](#active-directory)
* [Lessons Learned](#lessons-learned)
* [References](#references)

## Short & Sweet

Many organizations utilize tools such as Active Directory and Entra ID to control ***WHO*** can access their systems and ***WHAT*** the user is allowed to see and execute upon. In an effort to better understand how AD functions, I built a production-style hybrid Identity and Access Management (IAM) environment connecting an on-premises Active Directory (via virtual machine) to Microsoft Entra ID. Created from the ground up with PowerShell automation, segmented groups and OU (organizational units), and Role-Based Access Control (RBAC), it demonstrates how organizations provision and govern access securely across on-prem and cloud infrastructure.

### Tools used: Windows Server 2022 Virtual Machine, PowerShell, Active Directory, Entra ID, Policy Manager

## Security Landscape

We often liken business security structuring to that of a medieval castle or fortress. Where the physical and network security such as firewalls and access keys could be compared to the moats and drawbridges of old, one often overshadowed aspect is understanding who exactly is being let past the watchtowers and into our foyer. That's where Identity and Access management come in - by following the 3 (sometimes referred to as 4) pillars of IAM, we can better control who's allowed into our domain and once they're inside, for how long and what they have access to see and do within.

## The 4 Pillars

  **Authentication** - Is the user accessing our systems who they claim to be? This step includes verifying their credentials via things such as passwords, Two-factor Authentication (2FA), and digital certificates. This serves as our first line of defense against would be intruders.

  **Authorization** - What is the user allowed to see and do? Following the Principle of Least Privilege and Zero Trust architects, we should strive to only give permissions to user that are necessary for the tasks they would need to do their jobs effectively. So a financial officer wouldn't be able to reconfigure the firewall, but they would have access to accounting documentation and bookkeeping applications.

  **Auditing** - Are we keeping track of the above and ensuring that those systems are maintained properly? By reviewing the who's and what's of our processes, we can ensure that our systems are kept in compliance with regulations (such as the GDPR and other consumer privacy laws) and that internal users aren't abusing any privilages or being affected by permission creep (gaining extra permissions over time).

  **Administration** - How do we track our own users and roles? By creating a structured and procedural system for our users and hardware, we can control and better differentiate what each user is permitted to do. Administration isn't always considered a core tenant of the Pillars of IAM, but moreso the glue that binds the other three together.

## Setup

>Our dear friend Mary started her moving business as a side hustle months ago, and has been growing her brand with every job done. Now she's finally hit a point where it's official - she's been able to bring on some full time staff, and start working on longevity for her company. That's where I come in for this fictional organization. I'll be setting up her initial Active Directory listing, complete with various roles that her employees will fall under. Then, I'll add in her latest employee, Rudy Z, and move him into his new role within the Finance division. After, we'll say goodbye to one of our IT technicians, Sam J, as he moves on to a different job. This will showcase the whole JML cycle (joiner, mover, leaver), and show hands-on experience with both Active Directory and Entra ID as I sync up the virtual machine to the cloud.

I've chosen to break the company up into 4 departments each with their respective leaders/managers with slightly elevated permissions. 

![org.png](https://share.jotbird.com/images/20efa746-4f2e-4dd3-b937-3dcc1b8d5566.png)
*Organizational structure*

![vm.setup.png](https://share.jotbird.com/images/94062e9c-7f8c-4f73-96b5-432007f19616.png)
*Initial setup for the VM*

## Active Directory
After booting up the machine, I changed the properties to make the IP static and installed Active Directory on the VM. I then created our Organizational Units (OUs) to categorize our members into. Finally using a modified Powershell script, I was able to import all our users and add them into their respective roles.

![ad.before.png](https://share.jotbird.com/images/ef85d3e9-eb36-4c11-8537-1bb064a98dac.png)
*Base AD before adding groups*

![ad.groups.png](https://share.jotbird.com/images/115a90ba-482e-4077-95df-2f73fdaeacae.png)

*AD with OUs added in*

![ps.script1.png](https://share.jotbird.com/images/fb2c567b-08c5-4f78-b047-05fbd607b282.png)
![ps.script2.png](https://share.jotbird.com/images/67d8aa61-1262-4c3f-b392-762723862363.png)
*Powershell scripts to import users and assign roles*

![ad.after.png](https://share.jotbird.com/images/2dafec61-032e-4b56-9159-0d481542d3f9.png)

*AD after users were added in*

Once the initial company is setup, I added in our newest member, Rudy Z. Rather than add him via Powershell, I added him in manually and changed his permissions via powershell after to ensure he was properly moved.

![ad.rudy.add.png](https://share.jotbird.com/images/4dab7464-94cb-4e1e-8cee-c772819bdb48.png)
*Adding Rudy in manually*
![ad.rudy.move.png](https://share.jotbird.com/images/351127c9-39e4-4306-a269-bf2b78744ae2.png)
*Changing Rudy's role*

At this point, I chose to backup the AD and sync it with Entra ID. And this led to the biggest hurdle for my time spent on this project: simply trying to find the proper settings and permissions to ensure it synced. Luckily after a few hours I finally was able to set a second entraadmin account to hybrid status allowing it to function locally on the VM and within the cloud systems. This wasn't without a few hiccups, but eventually I made it work by changing my MFA settings and implementing a Temporary Access Pass for the entraadmin account. Normally these would be good steps to ensure that the roles had proper permissions in regards to Entra's roles and that MFA was turned on for all users, as is standard practice. I opted to use this time to play with the settings and better understand what policies were in place rather than changing it for the AD-created roles after the sync.

![entra.roles.png](https://share.jotbird.com/images/2070da4c-ec9b-40dd-8c9f-9aa1906b3e49.png)

![authentication.methods.png](https://share.jotbird.com/images/057d4600-193e-4e52-bb19-66039b3f6478.png)

![entra.sync.png](https://share.jotbird.com/images/e2661731-0540-4c7f-9b5a-66964dc041b6.png)
*Users synced to the cloud*

Finally, I went back to the VM and finished out the JML cycle by offboarding our friend Sam. Standard practice is to temporarily change the password, which you can see was done in the Powershell sessions, as well as ensuring that his role permissions were removed. Sam's account could then be deactivated rather than deleted after a brief window to ensure nothing else was tied to his old account. 

![sam.offload.png](https://share.jotbird.com/images/b2310fca-0cf9-4b60-8312-a0bc45f54e4b.png)
![sam.verification.png](https://share.jotbird.com/images/dbda9cb5-3bd7-470e-b63e-c20502bca4d3.png)

*Verifying Sam's roles*

Finally for the other members, I implemented a password policy to fit with the company's guidelines. This would also be where I'd change the MFA authentication types for users but as stated above, I opted not to after doing them for my main and admin accounts. I would also enable Self-Service Password Resets in an effort to cut down on how often IT is needed to assist with basic IAM tasks. And I attempted to login to Mary's Entra account but was denied since she didn't have the proper permissions to view anything. But it means her account creation was successful!

![password.policy.png](https://share.jotbird.com/images/c282138e-ef38-4345-a879-87e6707f7cce.png)
*Password Policy - set to change after 90 days and must meet complexity requirements*

![sspr.png](https://share.jotbird.com/images/8a5e4ddd-af44-4222-95f2-3f8fb865031a.png)
*Self-Service Password Reset - option not available for my paid tier of Azure*

![mary.login.png](https://share.jotbird.com/images/9f5a25dc-9865-458d-937b-068b664caf28.png)

*Mary's login attempt*

## Lessons Learned

As stated above, my biggest hurdles in this undertaking seemed to be getting my Active Directory to sync with the Entra ID servers. Through much trial and error, I was finally able to get the right login settings and sync them, which made the rest of the project a breeze. I also ran into a bit of an issue with my Azure account not having the proper licensing, meaning that I couldn't play with all the settings I had initially hoped to showcase, such as doing Self-Service Password Resets and doing a full test of password resets instead of a quick reset via the Entra portal. But all in all, the process was pretty smooth and I gained a lot of experience building out an active directory and with Powershell scripting.

Thanks for reading!


## References
[Server Setup](https://www.manageengine.com/log-management/cyber-security/promote-server-to-domain-controller-guide.html)

[PS Scripts Reference](https://identityfrontline.com/blog-post-2.html#phase-1)

[IAM Architecture](https://www.ibm.com/think/topics/identity-access-management)
