<img width="1512" height="2016" alt="IMG_6328" src="https://github.com/user-attachments/assets/0862a807-2ec7-4bc8-b581-18f780b56f76" />

<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />






<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>List of Prerequisites</h2>

- Install/ Enable Internet and Information Services (IIS) with CGI and common HTTP features
- Download and install PHP Manager for IIS
- Download and install the Rewrite Module
- Download PHP 7.3.8
- Download and install VC_redist.x86.exe
- Download and install MySQL 5.5.62
- Install osTicket v1.15.8
- Download and Install HeidiSQL
- Configured permissions and installed osTicket

<h2>Installation Steps</h2>

Step 1: Create a resource group in Azure

1. Navigate to the Microsoft Azure Portal
2. Sign in using your Microsoft AZURE account.
3. In the search bar at the top of the Azure Portal, type Resource group
4. Select Resource groups from the search results.
5. Click + Create
6. Select your Azure subscription
7. Enter RG-osTicket as the resource group name.
8. Select your preferred region.
9. Click Review + Create.
10. Once validation passes, click Create.

<img width="3024" height="4032" alt="IMG_3620" src="https://github.com/user-attachments/assets/6a43a486-8ae6-4499-b67d-042d6df03246" />


<img width="3024" height="4032" alt="IMG_3618" src="https://github.com/user-attachments/assets/4ea61317-026d-4427-a510-3a4455d55176" />

<img width="3024" height="4032" alt="IMG_3619" src="https://github.com/user-attachments/assets/d6aca161-28fe-4d03-b268-e99d20d962f8" />

<img width="3024" height="4032" alt="IMG_3617" src="https://github.com/user-attachments/assets/90f54575-e6a2-43aa-b21c-5e7bab88ed34" />

![image](https://github.com/user-attachments/assets/1f53cbee-c9d3-40d9-8229-d3f2a167dfd0)



Step 2: Create a Windows 10 Pro Virtual Machine (VM)

- Select the Resource group that was created
- VM name: VM-osTciket
- Select US East or US West region
- For availability options, select 'No infrastructure redundancy required'
- For security type select 'Standard'
- Image: Windows 10 Pro
- Size: 2 or 4 Virtual CPUs (vcpus)
- Choose your usernamde and password
- Check the box for Licensing
- Click Review + Create

<img width="3024" height="4032" alt="IMG_3437" src="https://github.com/user-attachments/assets/a579caac-3a35-4cee-bd56-183fc1c64db2" />

<img width="3024" height="4032" alt="IMG_3420" src="https://github.com/user-attachments/assets/a645088f-881b-4e1f-a191-4b2d0bdd38ac" />

<img width="3024" height="4032" alt="IMG_3421" src="https://github.com/user-attachments/assets/cf670a27-e796-4f36-8898-4d8f11aa739f" />

<img width="3024" height="4032" alt="IMG_3422" src="https://github.com/user-attachments/assets/f7d9e9fb-01b9-492f-ab4c-88581a1f970e" />

  <img width="3024" height="4032" alt="IMG_3423" src="https://github.com/user-attachments/assets/f2856740-ba9d-4f90-bb43-748f013060a7" />
  
<img width="3024" height="4032" alt="IMG_3424" src="https://github.com/user-attachments/assets/a29adc5a-b1c5-4305-8807-064366949da3" />

<img width="3024" height="4032" alt="IMG_3425" src="https://github.com/user-attachments/assets/5ac0248a-ab12-4ebd-ab0d-5989fd2b1533" />


Step 3: Connect to the Virtual Machine Using Remote Desktop

1. Navigate to Virtual machines within the Azure Portal.
2. Select VM- osTicket.
3. Locate the Public IP address on the virtual machine's Overview page.
4. Copy the public IP address
5. Open the Remote Desktop application on your computer.
6. Enter the public IP address in the computer or PC name field.
7. Click Connect.
8. Enter the username and password created during Step 2.
9. Accept the certificate prompt after confirming you are connecting to your VM.
10. Verify that the Windows desktop is displayed.

<img width="3024" height="4032" alt="IMG_3437" src="https://github.com/user-attachments/assets/e502c1d1-c431-4ce7-9f69-88ccdd1053ce" />

<img width="3024" height="4032" alt="IMG_3438" src="https://github.com/user-attachments/assets/4717549d-1155-4582-80c6-79cb6ecfec9c" />

<img width="3024" height="4032" alt="IMG_3439" src="https://github.com/user-attachments/assets/ed25e67d-a602-430b-8303-5ddd3b0718d6" />

<img width="3024" height="4032" alt="IMG_3440" src="https://github.com/user-attachments/assets/dab98632-2f1f-4b23-976c-ef07e9e1f6f2" />

<img width="3024" height="4032" alt="IMG_3441" src="https://github.com/user-attachments/assets/67536649-a509-46ff-97ce-108bd69091f5" />

Step 4: Install and Enable Internet Information Services (IIS)

1. Inside the virtual machine, right click the Windows Start button.
2. Select Run.
3. Type control and click ok.
4. Select Programs.
5. Click Turn Windows features on or off.
6. Expand Internet Information Services.
7. Expand World Wide Web Services
8. Expand Application Development Featuresand enable CGI
9. Expand Common HHTP Features and enable the required features.
10. Click ok to install IIS.
11. Open a web browser and navigate to http:localhost to verify that IIS is working.

<img width="4284" height="3242" alt="IMG_3458" src="https://github.com/user-attachments/assets/2e6b16ac-9566-4608-8a6c-fe098256ccf1" />

<img width="4284" height="5712" alt="IMG_3459" src="https://github.com/user-attachments/assets/732663d2-2cc3-456e-a625-5badddc3986a" />

<img width="4284" height="5712" alt="IMG_3460" src="https://github.com/user-attachments/assets/67db4b13-04a1-41d2-865e-73cbe0b11548" />

<img width="3024" height="4032" alt="IMG_3462" src="https://github.com/user-attachments/assets/e33d94b8-7e89-4e83-8f58-422ca25a32b6" />

<img width="3024" height="4032" alt="IMG_3463" src="https://github.com/user-attachments/assets/89f4147d-bba6-459d-8812-305a2a9f9f5d" />

<img width="3024" height="4032" alt="IMG_3464" src="https://github.com/user-attachments/assets/c8611cf5-4032-410d-8455-ef353b93253c" />

<img width="4284" height="5712" alt="IMG_3465" src="https://github.com/user-attachments/assets/94438a7e-db69-4e7b-a3d1-67a7c2bfc780" />

<img width="3024" height="4032" alt="IMG_3467" src="https://github.com/user-attachments/assets/0943a630-6884-4896-9ef5-5208b8869028" />


Step 5: Open the Installation files page 

- Download and install PHP Manager for IIS
- Download and install Rewrite Module
- Download and install PHP 7.3.8
- Download and install VC_redist.x86.exe.
- Download and install MySQL 5.5.62

<img width="3024" height="4032" alt="IMG_3471" src="https://github.com/user-attachments/assets/b89d74b4-eaaf-4f65-8ec4-648115e011c9" />

<img width="3024" height="4032" alt="IMG_3479" src="https://github.com/user-attachments/assets/252f2427-105b-4eb0-8c3b-aa9f62bb69ee" />

<img width="3024" height="4032" alt="IMG_3480" src="https://github.com/user-attachments/assets/1cbf4dca-8a1a-427f-924e-bc58ea70dda5" />

<img width="3024" height="4032" alt="IMG_3482" src="https://github.com/user-attachments/assets/c829845b-c497-4e75-baf4-cec5a95e8b6d" />

<img width="3024" height="4032" alt="IMG_3483" src="https://github.com/user-attachments/assets/30c66af6-a8ea-4304-9d51-81fdcd142d9c" />

<img width="3024" height="4032" alt="IMG_3484" src="https://github.com/user-attachments/assets/f0fd5fe3-4a12-4550-a7b5-478cb5bfa068" />

<img width="3024" height="4032" alt="IMG_3486" src="https://github.com/user-attachments/assets/91b661d2-a60f-4195-be08-ddcdf60a0174" />

<img width="3024" height="4032" alt="IMG_3487" src="https://github.com/user-attachments/assets/12cebaa6-b55d-437b-8209-bea4a8a95499" />

<img width="3024" height="4032" alt="IMG_3506" src="https://github.com/user-attachments/assets/95f91688-65d8-40cd-b03d-7e0be07a07ea" />

<img width="3024" height="4032" alt="IMG_3507" src="https://github.com/user-attachments/assets/3c64a820-d3d9-4380-ad15-41a263ecbff6" />

<img width="3024" height="4032" alt="IMG_3510" src="https://github.com/user-attachments/assets/8e6f19b7-afc5-476e-991e-4d070131cc94" />

<img width="3024" height="4032" alt="IMG_3511" src="https://github.com/user-attachments/assets/0681c56d-dff0-4ccc-8ab2-3ad2ea3cd20e" />

<img width="3024" height="4032" alt="IMG_3514" src="https://github.com/user-attachments/assets/20e676c4-4c5a-47bf-a283-0cbe428c5a00" />

<img width="3024" height="4032" alt="IMG_3515" src="https://github.com/user-attachments/assets/1366debf-1386-4c62-91b7-159a0fd77ddf" />

<img width="3024" height="4032" alt="IMG_3517" src="https://github.com/user-attachments/assets/1c7373e1-8ade-43ec-bcd3-225b246b93a2" />


Step 6: Register PHP in IIS

1. Search for the Internet Information Services (IIS) Manager.
2. Right-click the application and select 'Run as administrator'.
3. Select the server from the Connections panel.
4. Double-click PHP Manager.
5. Select Register new PHP version
6. Browse to C:\PHP\php-cgi.exe.
7. Click Open, then OK.

<img width="3024" height="4032" alt="IMG_3527" src="https://github.com/user-attachments/assets/b574bdce-5b2a-4692-8d19-bd791343a496" />

 <img width="3024" height="4032" alt="IMG_3528" src="https://github.com/user-attachments/assets/e10edd37-936f-4e9f-afe2-575cf78d1771" />

 <img width="3024" height="4032" alt="IMG_3529" src="https://github.com/user-attachments/assets/691c5b70-6aa6-41ea-8d34-0c612b5b2564" />

 <img width="3024" height="4032" alt="IMG_3530" src="https://github.com/user-attachments/assets/04d7b9ce-106f-4b88-ac8e-bbdfa1f75120" />

  <img width="3024" height="4032" alt="IMG_3531" src="https://github.com/user-attachments/assets/bfd593a3-cd57-47a6-9db8-599fd43fde52" />

  <img width="3024" height="4032" alt="IMG_3532" src="https://github.com/user-attachments/assets/11a054de-6f3e-420e-841e-7326a5e2f4f4" />

  <img width="3024" height="4032" alt="IMG_3533" src="https://github.com/user-attachments/assets/bc96796c-fb4e-4070-98c6-f0270c794420" />

  <img width="3024" height="4032" alt="IMG_3534" src="https://github.com/user-attachments/assets/517507cf-090b-40d9-bb53-00101da043c5" />

 <img width="3024" height="4032" alt="IMG_3535" src="https://github.com/user-attachments/assets/ecd0ab7b-d9d4-46ba-818c-a164649e2144" />
 
 <img width="3024" height="4032" alt="IMG_3536" src="https://github.com/user-attachments/assets/36180f0f-e647-426e-922b-605e7b76827c" />

  <img width="3024" height="4032" alt="IMG_3537" src="https://github.com/user-attachments/assets/9a6eb8db-7cdf-45b3-88d6-57aa34bf8f7a" />

  <img width="3024" height="4032" alt="IMG_3538" src="https://github.com/user-attachments/assets/62feb191-a2ea-4d9a-a5e5-6e5f2c3cc4cf" />

  
  Step 7: Download and Install osTicket

  1. Download osTicket v1.15.8.
  2. Extract the downloaded ZIP file.
  3. Locate the folder named upload.
  4. Open File Explorer and navigate to C:\inetpub\wwwroot.
  5. Copy the upload folder into the wwwroot directory.
  6. Rename the copied folder to osTicket.

<img width="3024" height="4032" alt="IMG_3544" src="https://github.com/user-attachments/assets/eb6b44cb-4262-4635-b8e9-7381fcd47def" />

<img width="3024" height="4032" alt="IMG_3545" src="https://github.com/user-attachments/assets/4eaad57c-82d4-4400-bf85-21c3ce123672" />

<img width="3024" height="4032" alt="IMG_3547" src="https://github.com/user-attachments/assets/a1c2b9f6-83e0-4455-8d3e-af36375db10f" />

<img width="3024" height="4032" alt="IMG_3548" src="https://github.com/user-attachments/assets/bbf77ca7-001c-4e6b-8b08-df88b053766c" />

 <img width="3024" height="4032" alt="IMG_3549" src="https://github.com/user-attachments/assets/6e365f02-c617-4445-abf6-2b7a0380e1c1" />

 <img width="3024" height="4032" alt="IMG_3550" src="https://github.com/user-attachments/assets/ce4bab73-4ec3-4a25-9c78-8a5fbecba4a6" />

 <img width="3024" height="4032" alt="IMG_3551" src="https://github.com/user-attachments/assets/2b6f5d84-9e6d-46eb-8223-b82c975c2913" />

<img width="3024" height="4032" alt="IMG_3552" src="https://github.com/user-attachments/assets/63487aa4-fe4a-4501-a69a-9667de1886fc" />

<img width="3024" height="4032" alt="IMG_3553" src="https://github.com/user-attachments/assets/7bcaef3a-0838-479e-8305-09cfe51c7741" />

<img width="3024" height="4032" alt="IMG_3554" src="https://github.com/user-attachments/assets/b3789653-7cbf-43d2-ba26-b16ee7789efb" />

<img width="3024" height="4032" alt="IMG_3555" src="https://github.com/user-attachments/assets/6ed18d6c-8c08-42a4-9ac4-365a4e17fbe5" />


Step 8: Access osTicket Through IIS

1. Open IIS Manager
2. Select the server and click Restart
3. Expand Sites in the Connections panel.
4. Expand Default Web Site.
5. Select osTicket
6. Click 'Browse :80 (http)' in the Actions panel.
7. Verify that the osTicket installation page opens in there browser.

<img width="3024" height="4032" alt="IMG_3556" src="https://github.com/user-attachments/assets/f2195c0a-2ed7-46c1-9c65-36749032fb54" />

<img width="3024" height="4032" alt="IMG_3557" src="https://github.com/user-attachments/assets/e8502532-1dd3-40aa-bd59-eb042a0456f2" />

<img width="3024" height="4032" alt="IMG_3559" src="https://github.com/user-attachments/assets/9795f723-66a9-4c8a-a04d-62ba962c1ea0" />

<img width="3024" height="4032" alt="IMG_3560" src="https://github.com/user-attachments/assets/578b49ac-4f02-441b-ab39-eb635dc77195" />


Note: If the webpage gives you an error, something is incorrect


Step 9: Enable Required PHP Extensions

1. Return to IIS Manager.
2. Expand Sites, then Default Web Site.
3. Select osTicket.
4. Double-click PHP Manager.
5. Select Enable or disable and extension
6. Locate and enable extensions: (php_imap.dll, php_intl.dll, php_opcache.dll)

<img width="3024" height="4032" alt="IMG_6317" src="https://github.com/user-attachments/assets/da74f578-361b-4ca1-b38a-271af389b9e6" />

<img width="3024" height="4032" alt="IMG_6318" src="https://github.com/user-attachments/assets/363e84c2-5c3d-4937-84d5-7e73dcc72358" />

<img width="1512" height="2016" alt="IMG_6319" src="https://github.com/user-attachments/assets/54eaa4b4-4d82-4565-b478-dadd7a9d2636" />

<img width="1512" height="2016" alt="IMG_6320" src="https://github.com/user-attachments/assets/24174c8f-fdb6-40e1-9572-25d304f67281" />

<img width="1512" height="2016" alt="IMG_6321" src="https://github.com/user-attachments/assets/cc5a7bb0-7fd8-4f2a-8470-328df58c91e8" />

<img width="1512" height="2016" alt="IMG_6322" src="https://github.com/user-attachments/assets/f37bbfcd-d947-4aaf-b16e-e8b8f9d226f9" />

<img width="1512" height="2016" alt="IMG_6323" src="https://github.com/user-attachments/assets/6e1140eb-13aa-4f60-aa9c-50b2322966cf" />

<img width="3024" height="4032" alt="IMG_6324" src="https://github.com/user-attachments/assets/24ae4c4c-20d9-45ae-9270-62d833c79304" />

<img width="1512" height="2016" alt="IMG_6325" src="https://github.com/user-attachments/assets/e8b77d1e-5a19-4ed4-a9e7-eba2e737536d" />

<img width="3024" height="4032" alt="IMG_6326" src="https://github.com/user-attachments/assets/9d7d060f-b283-4f47-9d64-dfcdb9495bb3" />


Step 10: Configure the osTicket Configuration File

1. Open File Explorer.
2. Navigate to C:\inetpub\wwwroot\osTicket\include.
3. Locate ost-sampleconfig.php.
4. Rename the file to out-config.php.
5. Right-click the renamed file and select Properties.
6. Select the Security tab.
7. Click Advanced.
8. Configure temporary write permissions for the IIS application identity so the installer can update the configuration file.
9. Click Apply, then OK.

<img width="1512" height="2016" alt="IMG_6328" src="https://github.com/user-attachments/assets/21e7bb95-6a62-4864-a680-d06bd0d94da3" />

<img width="1512" height="2016" alt="IMG_6329" src="https://github.com/user-attachments/assets/4ea9a8eb-db2a-4e79-b6b8-1df118dd5560" />

<img width="1512" height="2016" alt="IMG_6330" src="https://github.com/user-attachments/assets/6d018238-808d-4ad6-9dcf-d914c9bc3e57" />

<img width="1512" height="2016" alt="IMG_6331" src="https://github.com/user-attachments/assets/6df8ca1c-5b06-4755-9b74-47388ad1a54e" />

<img width="1512" height="2016" alt="IMG_6332" src="https://github.com/user-attachments/assets/0207b980-7bbf-49b9-bcc2-fab2b6ae0970" />

<img width="1512" height="2016" alt="IMG_6342" src="https://github.com/user-attachments/assets/009d4663-e38e-4d97-8b2b-9221bd495a1e" />

<img width="1512" height="2016" alt="IMG_6343" src="https://github.com/user-attachments/assets/b141f432-d0fb-46b5-85f7-f3b7d417fabc" />


Step 11: Create the osTicket Database

1. Download and install HeidiSQL.
2. Launch HeidiSQL
3. Click New to create a database session.
4. Configure the connection.
5. Click Open.
6. Right-click the connected database session.
7. Select Create new, then Database.
8. Enter osTicket as the database name.
9. Click OK.

<img width="1512" height="2016" alt="IMG_6349" src="https://github.com/user-attachments/assets/fce04263-5c5f-40e6-80d4-04ffd7bf17ce" />

 <img width="960" height="1280" alt="IMG_6353" src="https://github.com/user-attachments/assets/26140f68-a67d-45d1-ad34-05c55f122e46" />

 <img width="1512" height="2016" alt="IMG_6354" src="https://github.com/user-attachments/assets/156b99cd-b700-4003-a62a-6282c34ec46d" />
 
<img width="1512" height="2016" alt="IMG_6355" src="https://github.com/user-attachments/assets/29f2624b-f4b0-484f-8833-0632b1d3ef16" />

<img width="1512" height="2016" alt="IMG_6356" src="https://github.com/user-attachments/assets/6f52b780-8413-4665-a4f6-def426b35639" />

<img width="1547" height="2063" alt="IMG_6366" src="https://github.com/user-attachments/assets/7f7ac463-7e3c-483a-834d-68a402bacb97" />

<img width="1547" height="2063" alt="IMG_6367" src="https://github.com/user-attachments/assets/96e48340-2664-4dc7-9838-08708e4f85b3" />

<img width="960" height="1280" alt="IMG_6368" src="https://github.com/user-attachments/assets/a899efb3-b9d4-4b6d-b957-a12caa4e022f" />

<img width="1547" height="2063" alt="IMG_6370" src="https://github.com/user-attachments/assets/c9e54b45-628b-433d-abd8-da5479f7390b" />


Step 12: Complete the osTicket Installation

1. Return to the osTicket installation page.
2. Click Continue.
3. Complete the help desk configuration
4. Click Install Now
5. Verify that the successful confirmation page appears.

<img width="1547" height="2063" alt="IMG_6372" src="https://github.com/user-attachments/assets/49ec6b26-6bf3-4a88-ab64-187e9453c380" />

<img width="1512" height="2016" alt="IMG_6373" src="https://github.com/user-attachments/assets/48ed5a8a-2a27-4af0-ab4f-7cce5ccdb886" />

<img width="1512" height="2016" alt="IMG_6374" src="https://github.com/user-attachments/assets/92a43189-2d47-440d-bc56-5303db6a2e24" />

<img width="1512" height="2016" alt="IMG_6375" src="https://github.com/user-attachments/assets/92bb09b0-7f05-4a55-a0e8-0960bbba587f" />

<img width="3024" height="4032" alt="IMG_6376" src="https://github.com/user-attachments/assets/7c4ace3d-c974-473f-94ef-a52fde5b340b" />



  Congratulations, osTicket has been installed successfully!


Step 13: Verify the osTicket Installation

1. Open a web browser inside the virtual machine.
2. Navigate to http://localhost/osTicket/scp.
3. Enter the administrator credentials craeted during installation
4. Click Log In.
5. Verify that the osTicket Staff Control Panel is displayed.
6. Navigate to http://localhost/osTicket to verify that the customer- facing support portal is accessible.

<img width="1512" height="2016" alt="IMG_6379" src="https://github.com/user-attachments/assets/a4d3fedc-dbdb-42e0-a375-e1dce98bdc9e" />

<img width="1512" height="2016" alt="IMG_6380" src="https://github.com/user-attachments/assets/5a12fedd-3439-4bf9-89dd-676d430ffd19" />

<img width="2109" height="2812" alt="IMG_6381" src="https://github.com/user-attachments/assets/00a2f08a-8a35-494b-8968-5103ece4a5da" />

<img width="2109" height="2812" alt="IMG_6382" src="https://github.com/user-attachments/assets/12c8b9d4-0aa9-42c3-816e-8f3d41009878" />











  








<br />
