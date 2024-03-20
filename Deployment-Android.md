# Ipos Android Installation Guide

## Installing Each Component

### 1.1 IIS (Internet Information Services)

Download the archive "WebServiceInstaller.7z" from the address http://portal.sbsoftware.ro/ipos/Android/ and extract it to the "C:\BBC" directory of the store. 

Within the extracted directory, please run "MasterInstall Win10,Win8 x64" ( x86 for Windows 10, 32-bit ) **WITH ADMINISTRATOR PRIVILEGES**. 

Then, press the `space` key (when your command prompt looks like the one in the image below), and the installation process will begin.

![WebServiceInstaller](https://github.com/DRainBBC/Semnatura/assets/148052708/1bb49dcc-a0b3-4c54-8f12-a43dd7158e63)

Proceed with `next` until a pop-up appears with two installation options (custom and default). Select the custom installation, and keep only the "SelfSSL 1.0" option checked, as illustrated in the image below. Uncheck the other options.

![InstallShield ](https://github.com/DRainBBC/Semnatura/assets/148052708/07557c63-f2a2-4778-80b8-9d10bd7b7ce7)

Finally, click `Yes` as shown in the image below, and the IIS installation will be completed.

![Editor registro di sistema](https://github.com/DRainBBC/Semnatura/assets/148052708/98157b07-f12c-411d-8c1b-0b0848092145)

To verify if IIS is installed, search for "**IIS**" in the menu bar, and the result should appear as illustrated below.

![IIS](https://github.com/DRainBBC/Semnatura/assets/148052708/6be9205e-cdb0-40b6-9f7e-8d1178ca71c7)

### 1.2 Web Services


#### 1.2.1 Compatibility Between Web Services and Database (DB)
The higher version of the web service (WS) ensures compatibility with the features of the previous version of the database (DB). Specifically, a WS version with a higher number than the DB version is guaranteed to support all the features presented in the previous version of the database.

#### 1.2.2 Compatibility with the Database
The latest version of the IPOS database is accessible when downloading the latest version of the Ipos application. 
Upon first login, the database will be automatically updated. In the accompanying image, it can be observed that a newer version of the IPOS application has been installed, and the database has been updated accordingly. If DBVersion does not appear in the database properties, it will be manually inserted by taking the version of the IPOS application. (This DBVersion is inserted in the "extended properties" of the respective DB property).


![DB](https://github.com/DRainBBC/Semnatura/assets/148052708/61266010-e15e-490f-a095-e01e3111595a)


#### 1.2.3 Where to Find the Latest Version of Web Services

The latest version of web services can be accessed in [BBC FTP]. To access this BBC FTP, please use AnyDesk with the address "bbcftp1@ad", and the corresponding password can be found in KeePass at the location → SB Software → BBC FTP.

![KeePass](https://github.com/DRainBBC/Semnatura/assets/148052708/3c32f534-20b4-4495-a128-8798f45fb543)

Location of the latest version of WS.

![WS](https://github.com/DRainBBC/Semnatura/assets/148052708/56b4976f-a4e0-4483-ae83-8a264300990c)

The path and exact locati on of the latest WS version.

#### 1.2.4 Web Services Installation

**THIS PARAGRAPH IS EXECUTED ONLY IF IT IS A NEW CLIENT** 

Create the folder "WS-CLIENT_NAME" in the "C:" directory of the BBCFTP. In this folder, copy the latest version of web services from the "C:\WS-IPOS-LATESTVS" directory.

Modify the path where setting name='PublishPath' from the "C:\BBC\IposUpdater" folder on the store PC (using, for example, Notepad+ or simple notepad), of the file "iposUpdater.exe.config", as illustrated in the image below.

![Paragraph](https://github.com/DRainBBC/Semnatura/assets/148052708/29dda8db-2d19-4ebe-8d6b-a14173bd07aa)

In this case, the installation is performed on a Virgo store.

Run the **SCHEDULED OPERATION** "IposUpdater", created during the installation of the IPOS kit on the store, which will download and install web services on the PC.

Check the installation status by following the log: "IPOS.Updater.TraceYyyy_mm_dd" with the path: "C:\BBC\Logs\yyyy_mm\IPOS.Updater".

#### 1.2.5 Updating Web Services (if needed)

To update the latest version of web services, copy from "WS_Latest versions" to the client's folder where you want the WS update (See 1.2.3 for more information).
Run the scheduled operation "IposUpdater" again to apply the new web services. Otherwise, the operation will run automatically every 4 hours if immediate assignment of the new WS is not desired.

#### 1.2.6 Verifying Web Services Functionality

To verify the current version of the WebService, open the browser and enter the address: "http://localhost/IposVision/v4/PromoEngine/api/Version/GetVersion" in the "Search" bar, and the current version of the WS should be displayed as shown in the image below.

![localhost](https://github.com/DRainBBC/Semnatura/assets/148052708/172c18e9-881d-4a71-8fe2-ee28cad9cd7a)

Verification of Web Services functionality can be performed using the "CheckIposVisionWebServices" application from the "C:\BBC\WebServiceInstaller" directory of the respective PC. The result should be similar to the one presented in the image below to confirm the correctness of the operation.

![CheckIposVisionWebServices](https://github.com/DRainBBC/Semnatura/assets/148052708/bacb6d78-6733-4a7c-881d-f296e7b0ee84)

## 2. Android Application

### 2.1 Compatibility with Web Services

To ensure proper operation, please verify that the current version of the Android application uses at least the Web Services mentioned in the download link of "IposAndroid," available at: "http://portal.sbsoftware.ro/ipos/Android/".

![Portal sb](https://github.com/DRainBBC/Semnatura/assets/148052708/de1dc97b-3608-4600-ae81-61cd01a7eb57)

### 2.2 Latest Application Version

The latest version of the Android application can be found on our internal platform. Access "http://portal.sbsoftware.ro/ipos/Android/".

### 2.3 Installing the Android Application

Download the Android application to the handheld from "http://portal.sbsoftware.ro/ipos/Android/", using the first link available on this page, and initiate the downloaded installer.

### 2.4 Verifying Functionality

Connect to IPOS using "iposadm" as the password and then press the `save` . Finally, the menu will appear as shown in the image below:

![Android settings](https://github.com/DRainBBC/Semnatura/assets/148052708/a52ab702-ce04-4196-8c3b-cb3429457485)

After entering the data into the application interface:
- **Data Source** : Database the application works on (StoreServer PC IP).
- **StoreId**: Store Id of the store.
- **Logistic Mode**: When checked, activates the logistics mode; otherwise, you are in the cash mode.
- **Cash Register** : Default value 1 (In case there are multiple cash registers in the store, it is incremented).

Press the `Prova` . Finally, the result should be presented in accordance with the image below:

![Connessione stabile](https://github.com/DRainBBC/Semnatura/assets/148052708/1b13fbb4-6f1d-48c0-aed6-579532583850)

In the final step, after authentication with the ID "admin" and the corresponding password, the following interface should open:

![Interface](https://github.com/DRainBBC/Semnatura/assets/148052708/d9d9d338-084f-4632-b552-49fc9bf4043d)

