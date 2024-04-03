# Manual Headquarter Server Installation

1. **Download**: [Microsoft SQL Server](https://www.microsoft.com/en-us/Download/confirmation.aspx?id=101064).

2. **Installation Procedure**:
   - Download Microsoft SQL Edition using the provided link.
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

- Complete the installation.

3. **Download SQL Server Management Studio (SSMS)**:
   - [Download SSMS](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16).
   - Restart the system upon installation completion.

4. **Backup Transfer**:
   - Copy the backup of the new machine to 10.5.6.156 in the "Template" folder with password "BBCTech20".

5. **SQL Server Configuration**:
   - Enter the credentials.
   - Right-click on the Database -> Restore Database -> Select "Device" and add the backup file.
   - Create a new login with specified credentials and assign the "sysadmin" role in server properties.

6. **Ipos Installation**:
   - Download from [http://portal.sbsoftware.ro/ipos/Releases/](http://portal.sbsoftware.ro/ipos/Releases/).
   - Install using password "iposadm".
   - Connect the application strings to the new SQL server created.
   - Create a new license and add it to the license code.
   - Log in as administrator (Username: Admin, Password: 111) in Backoffice.

7. **Configuration on SQL Server Configuration Manager**:
   - Expand SQL Server Network Configuration -> Protocols for IPOs -> TCP/IP.
   - Set TCP port to 1433.
   - Restart SQL Server (IPOS) service.
   - Configure Windows Defender Firewall to allow traffic on port 1433.