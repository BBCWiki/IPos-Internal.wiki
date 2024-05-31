# Installation guide Ipos Wishlist

## 1. Installation of IposVision WebServices

Install the 3 WebServices used for iOS (PromoEngine, ContactsOData & PaymentTerminalOData). A guide of the installation can be found [here](https://github.com/BBCWiki/IPos-Internal/wiki/WS-Deployment).

Go to C:\inetpub\wwwroot\IposVision\v4 and create a folder named IposWishlist.

## 2. Install Ipos Wishlist

### Download and configure

Download and install the Microsoft .NET 6 Hosting bundle from [here](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-6.0.31-windows-hosting-bundle-installer).

Download the **IposWishlist.ZIP** archive from the [portal](http://portal.sbsoftware.ro/ipos/).

Unarchive the contents of the file to **C:\BBC**.

Modify the **IPosWishlist.SetParameters** and configure the Site Name 

`  <setParameter name="IIS Web Application Name" value="Default Web Site/IposVision/v4/IposWishlist" />`.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/c39ad15d-7b43-428b-b54d-a2cab43e8d91)

### Installation

Open a Command Prompt window as administrator (cmd.exe) and change the directory to **C:\BBC\IposWishlist** by executing the following command line:

`cd C:\BBC\IposWishlist`

Test the installer to make sure there are no errors by executing the following command:

`cmd /k IPosWishlist.deploy.cmd /t`

If there are no errors, proceed to run the command to install the web application

`cmd /k IPosWishlist.deploy.cmd /y`

### Check Installation

Reopen IIS and check that the **IposWishlist site** is present.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/10ae532d-ddaa-4475-99ee-72a0b5c8c485)

You can check which App Pool IposWishlist is part of by clicking on **IposWishlist site **on the left and select **Advanced Settings** (**Impostazioni avanzate**) from the right side of IIS.
Go to Application Pools (Pool di applicazioni) and right click on the App Pool of which IposWishlist is part of (usually DefaultAppPool) and choose **Advanced Settings** (**Impostazioni avanzate**).
Set the **Load User Profile** (**Carico profilo utente**) setting to **False** and save by pressing OK.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/9554e7b7-e491-4036-a140-208f057dd1f5)

Select **Impostazioni predefinite pool di applicazioni** from the right, and set **Enable 32-bit apps** (*Attiva applicazioni a 32 bit**) to true.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/5ca73f1d-c9fe-4afb-9575-8954c6515b10)

In IIS, click on **IposWishlist** site on the left and double-click on **Authentication** (**Autenticazione**).

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/2bab87dd-df08-4ff8-aadc-e7d2ea0ba7f8)

Right-click on **Windows authentication** (**Autenticazione di Windows**) and select **Enable** (**Abilita**).

