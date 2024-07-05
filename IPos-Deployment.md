# Instructions for Creating/Updating the Application with MageUI

# 1. Open **MageUI.exe**
   
   - For PC with VS:
     ```
     C:\Program Files(x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.8 Tools\mageui.exe
     ```
   - For other PCs: 
   
     Download from Internet 

# 2. Create/Update the customer's **Manifest**

## 2.1. Create customer's **Deployment Manifest**

- Press **Open a manifest file** button

- Search in **10.5.6.114\wwwroot\IPOS\Releases** the 'IPOS' App Manifest and drag it into the Mage App.

![image_2024_07_05T11_17_41_810Z](https://github.com/BBCWiki/IPos-Internal/assets/165676245/d000e18b-a16a-4efc-91e9-05685e8f60ce)

- Press **CTRL+S**, and find the TemporaryKey, as in the image below.
- The password is identical to the password used by the 'ipos' user in SQL.
<img width="638" alt="Screenshot 2024-07-05 144412" src="https://github.com/BBCWiki/IPos-Internal/assets/165676245/a7f93ad4-f5d2-45cb-affb-f08afe945292">

- From **Riferimento all'applicazione** you have to copy the version and paste it into **Nome** as below.
- After you set the version, do again the prcodeure with pressing **CTRL+S** button. The key you take from the same path and the same password must be used too.
![image_2024_07_05T11_33_21_696Z](https://github.com/BBCWiki/IPos-Internal/assets/165676245/bb3db93f-e2a9-4cc7-94b2-febdad7cde95)

- In the final you go back to **10.5.6.114\wwwroot\IPOS\Releases**, and copy the **IPOS** App Manifest, and paste in the same folder as 'clientname-tipulApplicatie(test,prod,sede etc)-IPOS'.
![image_2024_07_05T11_36_02_560Z](https://github.com/BBCWiki/IPos-Internal/assets/165676245/fb969981-f24f-477e-addb-077d4d1e03a6)



## 2.2. Edit customer's **Deployment Manifest**
   - Open deployment manifest specific for the environment to Update: Ipos-< Customer >-< Environment >.application (with Drag and drop on MageUI)

![Mageui](https://github.com/BBCWiki/IPos/assets/164161230/0b314807-51fc-46c4-b138-66ac1b9550aa)

![Releases Test](https://github.com/BBCWiki/IPos/assets/164161230/de14984c-a145-488b-86ab-d03b53a39cf6)

# 3. **Save and sign with certificate**

   - Press CTRL-S to `Save`. In the SigninOptions press "..." and select the certificate "StorEvoShopXXXXXX.pfx" found in the release root

![Screenshot 2024-03-20 121526](https://github.com/BBCWiki/IPos-Internal/assets/164161230/0fb211a5-5fbb-4c70-bc93-ca0f44764b6c)

![IPOSapplication](https://github.com/BBCWiki/IPos/assets/164161230/804cac28-5144-420f-9ecf-a9266dfb5122)

![Screenshot 2024-03-20 121250](https://github.com/BBCWiki/IPos/assets/164161230/9e5c71c2-370e-4be3-882e-bbcfe3477855)

# 4. **Update Application Manifest**
   
- Go to [Application Reference] list option and "Select Manifest".  

![Screenshot 2024-03-20 121337](https://github.com/BBCWiki/IPos/assets/164161230/e71a83b9-dc0f-4d43-8b4b-d4d5a974d87b)

   - Choose the Ipos.exe.manifest from the folder relative to the version to be updated

![Screenshot 2024-03-20 121415](https://github.com/BBCWiki/IPos/assets/164161230/eed5a03d-9a89-4b5e-8171-e717e845c70b)

![Screenshot 2024-03-20 121436](https://github.com/BBCWiki/IPos/assets/164161230/6f65175e-47ad-4a10-8575-c93e11ddf5d8)

![Screenshot 2024-03-20 121250](https://github.com/BBCWiki/IPos/assets/164161230/de165de6-0e9c-4f9b-abf8-f30b8e6eb32c)

  - Go to [Name] list option and update the Version in General by setting the version to install (see in Application Reference)

![Screenshot 2024-03-20 121526](https://github.com/BBCWiki/IPos/assets/164161230/2987bb8b-b0ac-4ecc-8e2c-142df8946539)

# 5. **Save and resign** (same as step 3)

**(Optional) Run installation**
   - Open and close **IPOS** 2 times and check that the version is updated
