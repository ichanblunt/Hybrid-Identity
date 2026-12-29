# Hybrid-Identity
<img width="2720" height="2000" alt="entra_cloud_sync_architecture" src="https://github.com/user-attachments/assets/949b8b84-2aec-4a99-b94a-4075d7601cc0" />

The first step is to find the Entra connect tab, click cloud sync (faster than connect sync) and create a new configuration. For the lab, we will be transferring account data from AD to the Microsoft tenant.  
<img width="1182" height="1042" alt="Screenshot 2026-12-21 110241" src="https://github.com/user-attachments/assets/8cbf9de1-3c53-4686-a011-72cec700df51" />

Next, the AD server machine will need to download the on-premises agent. Make sure enable password hash sync is checked as the password for a user will be the same for both AD and Microsoft services. Also, when downloading, make sure to use the global administrator username and password rather than a general administrator account. 
<img width="1501" height="662" alt="Screenshot 2026-12-21 111200" src="https://github.com/user-attachments/assets/cd248024-2111-4802-b934-889baf38cf96" />

<img width="763" height="472" alt="Screenshot 2026-12-21 112520" src="https://github.com/user-attachments/assets/e913b1fd-fd1b-4c5c-85a9-f5064b279800" />

Once the download is complete, I can see the domain. 
<img width="922" height="452" alt="Screenshot 2026-12-21 113655" src="https://github.com/user-attachments/assets/3db60c77-36e3-452b-ba81-4e2666899cc4" />

I will only be scoping 1 specific organizational unit instead of adding all users from AD. 
<img width="955" height="715" alt="Screenshot 2026-12-21 160218" src="https://github.com/user-attachments/assets/6036168d-e36b-4abd-adce-11c5a5c29dd6" />

The distinguished name can be found in the properties of the OU. 
<img width="812" height="472" alt="Screenshot 2026-12-21 160823" src="https://github.com/user-attachments/assets/747dab5e-f3cc-4622-939f-2b465ef08a8a" />

Lastly, review and enable will need to be clicked in the overview section. The user from the on-premises server has now been added.
<img width="1262" height="717" alt="Screenshot 2026-12-21 161813" src="https://github.com/user-attachments/assets/eb0664ca-afb2-4a43-87e8-e01ca7a77e49" />

 

Error Troubleshooting- 

Make sure to use the global administrator account when connecting with the provisioning agent, otherwise there will be an error when trying to sync accounts. 

When scoping filters to the OU, make sure to use the distinguished name rather than the actual OU name.  
 
If you ever need to remove users after adding them to the tenant, it's important to make sure the accidental deletion threshold can handle the number of users you'll be removing.  

Password hashed sync needs to be turned on for passwords to sync from AD to cloud. 
