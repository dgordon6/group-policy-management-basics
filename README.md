# Group Policy Management Security Policy Basics<p align="center">
<img width="1200" height="627" alt="image" src="https://github.com/user-attachments/assets/3d0f8154-d581-4962-8a61-f64d770c6c7d" />



</p>

<h1>Group Policy Management Security Policy Basic Uses </h1>
For this project, I display how to use the Group Policy Management tool and show basic uses of security policies and what it can be used to do within a domain. Group Policy Management is used to set rules that control the environment of the computer. This effects both the users and the computers within a domain.<br />



<h2>Environments and Technologies Used</h2>

- VirtualBox (Virtual Machines)
- Group Policy Management Console (GPMC)
- Active Directory

<h2>Operating Systems Used </h2>

- Windows Server 2022</b> 

<h2>List of Prerequisites</h2>

- Domain controller


<h2>Steps</h2>

<p>
<img width="1018" height="765" alt="Screenshot 2025-10-24 165929" src="https://github.com/user-attachments/assets/f2bf5a0f-7062-490d-8616-e668785eceb6" />


</p>
<p>
First, from the Server Manager, I went to "Tools" in the upper right hand corner of the screen and clicked "Group Policy Management".
</p>
<br />

<p>
<img width="1020" height="770" alt="Screenshot 2025-10-24 170037" src="https://github.com/user-attachments/assets/0d2d34c4-34f2-4902-a2ad-1605954464bb" />


</p>
<p>
From the toolbar on the left, I expand: "Forest", then "Domains", then "Group Policy Objects", then finally "Default Domain Policy". I right clicked "Default Domain Policy" and I clicked Edit to be able to adjust the group policy objects.
</p>
<br />

<p>
<img width="1022" height="771" alt="Screenshot 2025-10-24 170311" src="https://github.com/user-attachments/assets/82db135a-0129-41e8-b095-57fad8503338" />



</p>
<p>
I am able to adjust many different computer configurations. For the scope of this project, I just focused on security settings. From here, I am able to administer and change settings related to domain user accounts. For example, I am able to change minimum and maximum password age as well as minimum password length for the users of the domain.
</p>
<br />

<p>
<img width="1020" height="768" alt="Screenshot 2025-10-24 170545" src="https://github.com/user-attachments/assets/bf559264-a9ea-4584-9fcc-36174644b16d" />



</p>
<p>
From Account Lockout Policy, I am able to adjust account lockout durations and thresholds. It is important to note that this is done in accordance to the work environment, which varies from place to place and with each organization. 
</p>
<br />

<p>
<img width="1019" height="769" alt="Screenshot 2025-10-24 174044" src="https://github.com/user-attachments/assets/9a326395-8de6-4f77-bd4a-6c32d6ffdcb3" />



</p>
<p>
For this project, I arbitrarily changed some security settings, including account lockout threshold. Once I adjusted the security settings, I went back to "Default Domain Policy", clicked settings and scrolled down to see the changes that I had made and the newly enforced security settings.
</p>
<br />
