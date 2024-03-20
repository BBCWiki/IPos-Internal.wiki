# Instructions for Updating the Application with MageUI

1. Open **MageUI.exe**
   - For PC with VS:
     ```
     C:\Program Files (x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.8 Tools\mageui.exe
     ```
   - For other PCs: 
     
     Download from Internet 

2. Edit customer's **Deployment Manifest**
   - pen deployment manifest specific for the environment to Update: Ipos-<Customer>-<Environment>.application (with Drag and drop on MageUI)

3. **Save and sign with certificate**
   - Press CTRL-S to `Save`. In the SigninOptions press "..." and select the certificate "StorEvoShopXXXXXX.pfx" found in the release root

4. **Update Application Manifest**
   - Go to [Application Reference] list option and "Select Manifest".  
   - Choose the Ipos.exe.manifest from the folder relative to the version to be updated
   - Go to [Name] list option and update the Version in General by setting the version to install (see in Application Reference)

5. **Save and resign** (same as step 3)

**(Optional) Run installation**
   - Open and close **IPOS** 2 times and check that the version is updated