# Instructions for Creating/Updating the Application with MageUI

# 1. Open **MageUI.exe**
   
   - For PC with VS:
     ```
     C:\Program Files(x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.8 Tools\mageui.exe
     ```
   - For other PCs: 
   
     Download from Internet 

# 2. Create/Update the customer's **Manifest**

## 2.1. Create a manifest for a new client(If you want to create a manifest, not updating one)

- Navigate to **\\10.5.6.114\wwwroot\IPOS\Releases** and duplicate **IPOS.application** file and rename it like **ClientName**-**PROD-SEDE/PROD-NEGOZI/TEST/CERTIFICZAIONE**-**IPOS**.application.

- After this step is done, open **MAGEUI.exe** app and drag the new IPOS application into it. Go to **Deployment Options** tab and modify the location.(instead of IPOS, place the new name of the application. In my case was the SCORPIONBAY application for PROD-NEGOZI).

![image](https://github.com/BBCWiki/IPos-Internal/assets/165676245/9da8f623-cf35-47ad-aba9-55c2305d4bc9)

- Press **CTRL+S** to save the modifications. You will have to select a file for the saving and a password. The fille (KEY) will be found in this path ; **\\10.5.6.114\wwwroot\IPOS\Releases** and you will select the key. For the password, it is the same as the SQL ipos password. After that, you press ok, and that's it.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165676245/c5383ec3-d089-437a-b2d6-e3552dc31c70)





## 2.2. Update manifest for an existing client (Only if you want to update an existing manifest)
   - Open deployment manifest specific for the environment to Update: Ipos-< Customer >-< Environment >.application (with Drag and drop on MageUI)

![Mageui](https://github.com/BBCWiki/IPos/assets/164161230/0b314807-51fc-46c4-b138-66ac1b9550aa)

![Releases Test](https://github.com/BBCWiki/IPos/assets/164161230/de14984c-a145-488b-86ab-d03b53a39cf6)

- Press CTRL-S to `Save`. In the SigninOptions press "..." and select the certificate "StorEvoShopXXXXXX.pfx" found in the release root

![Screenshot 2024-03-20 121526](https://github.com/BBCWiki/IPos-Internal/assets/164161230/0fb211a5-5fbb-4c70-bc93-ca0f44764b6c)

![IPOSapplication](https://github.com/BBCWiki/IPos/assets/164161230/804cac28-5144-420f-9ecf-a9266dfb5122)

![Screenshot 2024-03-20 121250](https://github.com/BBCWiki/IPos/assets/164161230/9e5c71c2-370e-4be3-882e-bbcfe3477855)

- Go to [Application Reference] list option and "Select Manifest".  

![Screenshot 2024-03-20 121337](https://github.com/BBCWiki/IPos/assets/164161230/e71a83b9-dc0f-4d43-8b4b-d4d5a974d87b)

   - Choose the Ipos.exe.manifest from the folder relative to the version to be updated

![Screenshot 2024-03-20 121415](https://github.com/BBCWiki/IPos/assets/164161230/eed5a03d-9a89-4b5e-8171-e717e845c70b)

![Screenshot 2024-03-20 121436](https://github.com/BBCWiki/IPos/assets/164161230/6f65175e-47ad-4a10-8575-c93e11ddf5d8)

![Screenshot 2024-03-20 121250](https://github.com/BBCWiki/IPos/assets/164161230/de165de6-0e9c-4f9b-abf8-f30b8e6eb32c)

  - Go to [Name] list option and update the Version in General by setting the version to install (see in Application Reference)

![Screenshot 2024-03-20 121526](https://github.com/BBCWiki/IPos/assets/164161230/2987bb8b-b0ac-4ecc-8e2c-142df8946539)

 - In the end do again the signing method (CTRL+S) like you did at the beginning, with the same key+password.

**(Optional) Run installation**
   - Open and close **IPOS** 2 times and check that the version is updated

