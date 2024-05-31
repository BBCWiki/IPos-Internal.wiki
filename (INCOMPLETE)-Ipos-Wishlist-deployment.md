# Installation guide Ipos Wishlist

## 1. Installation of IposVision WebServices

Install the 3 WebServices used for iOS (PromoEngine, ContactsOData & PaymentTerminalOData). A guide of the installation can be found [here](https://github.com/BBCWiki/IPos-Internal/wiki/WS-Deployment).

Go to C:\inetpub\wwwroot\ and create a folder named IposWishlist.

## 2. Install Ipos Wishlist

### Preparation

On Windows 10, open **Turn Windows Features on and off** (**Attiva o disattiva funzionalita di Windows**). Make sure the following features are enabled:

- .NET Framework 4.8 Advanced Services -> Servizi WCF -> Attivazione HTTP
- Internet Information Services -> Servizi Web -> Funzionalita HTTP comuni -> Reindirizzamento HTTP
- Internet Information Services -> Servizi Web -> Sicurezza -> Autenticazione Windows

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/ef294776-0289-46e8-9190-22728cca94c6)

Download and install the Microsoft .NET 3.1 Hosting bundle from [here](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-3.1.0-windows-hosting-bundle-installer).

Open IIS, right-click on **Sites** (**Siti**) and select **Add Website** (**Aggiungi sito web**).

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/146ae9d9-8f93-4328-b411-0b726867a9b2)

Set the name of the site to IposWishlist and select the content directory of the new created folder (**Go to C:\inetpub\wwwroot\IposWishlist**). On binding, set the type to **http** and select the port you want the app to work on.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/b674dd11-3711-4ca3-a59e-6750609302a1)

### Download and configure Ipos Wishlist

Download the **IposWishlist.ZIP** archive from the [portal](http://portal.sbsoftware.ro/ipos/).

Unarchive the contents of the file to **C:\BBC**.

Modify the **IPosWishlist.SetParameters** and configure the Site Name 

`  <setParameter name="IIS Web Application Name" value="IposWishlist" />`.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/c39ad15d-7b43-428b-b54d-a2cab43e8d91)

### Installation

Open a Command Prompt window as administrator (cmd.exe) and change the directory to **C:\BBC\IposWishlist** by executing the following command line:

`cd C:\BBC\IposWishlist`

Test the installer to make sure there are no errors by executing the following command:

`cmd /k IPosWishlist.deploy.cmd /t`

If there are no errors, proceed to run the command to install the web application

`cmd /k IPosWishlist.deploy.cmd /y`

------------------------------------------------------ CONFIG

### Check Installation

Reopen IIS and check that the **IposWishlist site** is present.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/10ae532d-ddaa-4475-99ee-72a0b5c8c485)

You can check which App Pool IposWishlist is part of by clicking on **IposWishlist site **on the left and select **Advanced Settings** (**Impostazioni avanzate**) from the right side of IIS.
Go to Application Pools (Pool di applicazioni) and right click on the App Pool of which IposWishlist is part of (usually DefaultAppPool) and choose **Advanced Settings** (**Impostazioni avanzate**).
Set the **Load User Profile** (**Carico profilo utente**) setting to **False** and save by pressing OK.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/9554e7b7-e491-4036-a140-208f057dd1f5)

Select **Impostazioni predefinite pool di applicazioni** from the right, and set **Enable 32-bit apps** (**Attiva applicazioni a 32 bit**) to true.

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/5ca73f1d-c9fe-4afb-9575-8954c6515b10)

In IIS, click on **IposWishlist** site on the left and double-click on **Authentication** (**Autenticazione**).

![image](https://github.com/BBCWiki/IPos-Internal/assets/165671770/2bab87dd-df08-4ff8-aadc-e7d2ea0ba7f8)

Right-click on **Windows authentication** (**Autenticazione di Windows**) and select **Enable** (**Abilita**).

