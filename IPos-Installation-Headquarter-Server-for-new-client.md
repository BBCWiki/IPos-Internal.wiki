# Manual Headquarter Server Installation

1. **Download**: [Microsoft SQL Server](https://www.microsoft.com/en-us/Download/confirmation.aspx?id=101064).

2. **Installation Procedure**:
   - Download Microsoft SQL Express Edition using the provided link.
   - Perform a custom installation and click on `Install`.
 
  ![image_2024_04_03T13_27_24_677Z](https://github.com/BBCWiki/IPos/assets/164161230/52f28ddc-dca2-4a03-812b-d913526afb29)

 - Select "New SQL Server" and follow instructions until `Next`.
   
 - In the "Feature Selection" section, select:
     
     ![image_2024_04_03T13_28_39_916Z](https://github.com/BBCWiki/IPos/assets/164161230/52a94794-50de-41a7-a5c4-42bc73bb281f)  
     - [x] Database Engine Services
     - [x] Data Quality Client
     - [x] Client Tools Connectivity
     - [x] Client Tools Backwards Compatibility
     - [x] Client Tools SDK
     - [x] SQL Client Connectivity SDK -> and click `Next`.
  
- Change the instance name to "IPos" and configure other options as needed.
   
   
![image_2024_04_03T13_33_18_787Z](https://github.com/BBCWiki/IPos/assets/164161230/9059c9d6-a5bc-4459-84c4-54acddcf05f1)

- In server configuration, select custom "Collation" and set "Collation designator" to "Latin1_General" selecting "Accent-sensitive".
   
![image_2024_04_03T13_37_03_830Z](https://github.com/BBCWiki/IPos/assets/164161230/3bc89520-8f94-42fc-93ef-f92e0d77c192)

- Then, navigate to DataBase Engine Configuration ⭢ Mixed mode ⭢ Password : BBCTech12 ⭢ `Add Current User` ⭢ Next

![image_2024_04_03T13_38_08_384Z](https://github.com/BBCWiki/IPos/assets/164161230/a29b7db3-82bc-4e5d-832e-22a212bf40b9)

- Complete the installation.

3. **Download SQL Server Management Studio (SSMS)**:
   
   - Enter the credentials.
   
   - Go to RemoteDesktop 10.5.6.156 (the password can be found in the keepas), update the ipos from the desktop to the latest version, login with user:admin and the general password for the fashion clients. After this is done, make sure that the Database HQR version is the latest one, backup it, and put it on the RemoteDesktop where you are initialising the new client.

   - Right-click on Database ⭢ Restore Database ⭢ Select Device, then on the three dots next to it, add the file with the backup where it was saved.

   - In Security, right-click ⭢ New Login ⭢ Login name: `IPos`, choose SQL Server Authentication -> Password: `BBCTech06`, Uncheck "Enforce password policy".

   - Then, under Server Roles, select: `sysadmin`.

4. **Backup Transfer**:
   - Start by accessing the portal: [http://portal.sbsoftware.ro/ipos/Releases/](http://portal.sbsoftware.ro/ipos/Releases/) from the client's associated file.
   - After installation, connect to settings using the password: `iposadm`.
   - In Application, select the 3 strings and modify them with the new data from the created SQL.
   - Subsequently, generate a new license. The generated license is added to the -> License Code.

![image_2024_04_03T14_09_24_044Z](https://github.com/BBCWiki/IPos/assets/164161230/a41f8fe2-200b-475c-b4a3-cd0917b995d9)

   - Finally, log in directly with:
     - Username: `admin`
     - Password: `1111` or `9999`
  
   - into the Backoffice.

5. **SQL Server Configuration**:
   - Enter the credentials.
   - Right-click on the Database → Restore Database → Select `Device` and add the backup file.
   - Create a new login with specified credentials and assign the "sysadmin" role in server properties.

   >[!NOTE]
   >
   >Note: Once the process is finished, you need to reboot


6. **Ipos Installation**:
   - Create the IPOS manifest using this documentation : [https://github.com/BBCWiki/IPos-Internal/wiki/IPos-Deployment](https://github.com/BBCWiki/IPos-Internal/wiki/IPos-Deployment)
   - Download from [http://portal.sbsoftware.ro/ipos/Releases/](http://portal.sbsoftware.ro/ipos/Releases/).
   - Install using password "iposadm".
   - Connect the application strings to the new SQL server created.
   - Create a new license and add it to the license code.
   - Log in as administrator (Username: Admin, Password: 1111 or 9999) in Backoffice.

7. **Configuration on SQL Server Configuration Manager**:
   - Expand SQL Server Network Configuration → Protocols for IPOs → TCP/IP.
   - Set TCP port to 1433.
   - Restart SQL Server (IPOS) service.
   - Configure Windows Defender Firewall to allow traffic on port 1433.


# Company and Store Configuration at Headquarters

## Customer Configuration

Open IPos in BackOffice ⭢ Registry ⭢ Basic Information ⭢ Companies (Modify the name for each customer company)

Stores ⭢ Add ⭢ Store code or denomination plus the name ⭢ Select = Company

Execute SQL to enable the Licenses button in BackOffice

SQL Copy code insert into SecuritySystemPermissions (OID,Name, Description,CategoryId)
values (NEWID(), 'sbLicenses', 'Registry ⭢ Base Informations ⭢ Licenses',3)
This activates the Licenses button in BackOffice

Close and reopen Ipos

Backoffice ⭢ on 2. Store -> Modify the license then add the Connection String (obtained from another server = Data Source=localhost\IPOS;Initial 
Catalog=HQR ;Integrated Security=False; User ID=ipos ;Password=BBCTech06 ;Connect Timeout=10 ;Application Name=IPOS)

If the customer doesn't want, we add the instance the customer desires (SQLExpress)

Devices Printer ⭢ manufacturer ⭢ Epson Intelligent = save





