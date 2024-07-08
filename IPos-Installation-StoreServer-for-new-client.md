## How to Download what is necessary for the installation
Here you can download the [kit](http://portal.sbsoftware.ro/ipos/Releases/Kit/) for the installation. 

 >[!NOTE]
   >
   >You also need to download a zip file from: [https://www.7-zip.org/](https://www.7-zip.org/), to un-zip the download.

Create the IPOS manifest for a Store using this documentation [Negozi Manifest Creation](https://github.com/BBCWiki/IPos-Internal/wiki/IPos-Deployment)

IPOS can be downloaded from [IPOS](http://portal.sbsoftware.ro/ipos/Releases/), and select the link that matches your client necessity.
## Where to install
After downloading, create a folder named BBC on drive C -> within it, create a folder named SQL that will contain the kit.

>[!NOTE]
   >
   >in sql folder will be only the 4 extracted items like in the photo bellow.

![image_2024_04_05T09_45_54_598Z](https://github.com/BBCWiki/IPos/assets/165676245/c744a287-408e-4600-8b66-09b35c5ab3c1)

## Settings for the installation
Open Ipos and enter only the password: `iposadm`, then click on Settings 

![image_2024_04_05T09_49_31_745Z](https://github.com/BBCWiki/IPos/assets/165676245/f0b725a5-c2d1-4307-b176-2edb21391bff)

>[!NOTE]
   >
   >a pop-up window will appear with "Retry" or `Cancel` and click on `Cancel`.

Go to Application -> and modify (in Central Server we will the IP of the SEDE as server name, for example: `10.5.6.180` we will select -> SQL Server Authentication and login -> `ipos - BBCTech06` and Database -> `HQR`.

![image_2024_04_05T09_50_56_649Z](https://github.com/BBCWiki/IPos/assets/165676245/7afa7580-0096-4cac-8786-88edfaf30fca)

Then -> test connection and if everything is okay a pop-up window with `OK` will appear.

Go to General -> and add Store Code and Cash Register 

## The start of the installation

Click on Initialize Store (multiple pop-up windows will appear and click `OK` on all of them) and when a pop-up window appears with restart and close -> click on `Close`.

![image_2024_04_05T10_03_12_043Z](https://github.com/BBCWiki/IPos/assets/165676245/e2f61245-3969-49fd-bbdf-323cd2f5b03b)

Then you will install SQL Server Studio with the location provided by them and wait for completion -> once completed click `Close` to start the SQL installation. After everything is installed, you should get something like this : 

![image_2024_04_05T13_36_06_947Z](https://github.com/BBCWiki/IPos/assets/165676245/de6f21ad-73c7-46a4-9002-77ad2559aa76)

## Verification

As the final step, go and login to IPOS with Username : 'ipos' and Password '1111'/'9999' and it should bring you in the same position like the photo bellow.

![image_2024_04_05T13_38_13_765Z](https://github.com/BBCWiki/IPos/assets/165676245/67efc27e-2900-47e8-9173-bc8030753e79)


