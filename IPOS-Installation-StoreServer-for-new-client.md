From the [Link](http://portal.sbsoftware.ro/ipos/Releases/Kit/), you can download the kit for the installation. 

 >[!NOTE]
   >
   >You also need to download a zip file from: [https://www.7-zip.org/](https://www.7-zip.org/)

After downloading, create a folder named BBC on drive C -> within it, create a folder named SQL that will contain the kit.

>[!NOTE]
   >
   >in sql folder will be only the 4 extracted items like in the photo bellow.

![image_2024_04_05T09_45_54_598Z](https://github.com/BBCWiki/IPos/assets/165676245/c744a287-408e-4600-8b66-09b35c5ab3c1)


IPOS can be downloaded from [IPOS](http://portal.sbsoftware.ro/ipos/Releases/), and select the link that matches your client necessity.

Open Ipos and enter only the password: `iposadm`, then click on Settings (a pop-up window will appear with "Retry" or "Cancel" and click on "Cancel").

Go to Application -> and modify (in Central Server we will input the IP server name of the office, for example: `10.5.6.180` we will select -> SQL Server Authentication and login -> `Ipos - BBCTech06` and Database -> `HQR`.

Then -> test control and if everything is okay a pop-up window with 'OK' will appear.

Go to General -> and add Store Code and Cash Register and click on Initialize Store (multiple pop-up windows will appear and click 'OK' on all of them) and when a pop-up window appears with restart and close -> click on "Close".

Then you will install SQL Server Studio with the location provided by them and wait for completion -> once completed click "Close" to start the SQL installation.