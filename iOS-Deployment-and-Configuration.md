# How to register devices on MDM

1. From iPad, open the Safari internet browser and connect to [http://mdmapple.bbctech.it](http://mdmapple.bbctech.it).

![mdmapple bbctech it](https://github.com/BBCWiki/IPos/assets/164161230/4656c988-132e-4948-8b7d-62b06b61a7ab)

2. When prompted for credentials, enter the Username and Password provided by BBC Support, then press the `Log In`.

![My Devices](https://github.com/BBCWiki/IPos/assets/164161230/89ee2798-f3a3-47f6-871b-99b3423b64d5)

3. You will see a page with all the Apple devices connected to your shop or user account. If there are multiple devices, locate and press the `ENROLL` corresponding to the iPad you are configuring (named "This iPad").

![Devices](https://github.com/BBCWiki/IPos/assets/164161230/866a3778-594a-4b7a-8b96-fd2f7da08620)

4. After pressing the `ENROLL` button, you'll be prompted with a question; select `Allow`.

![Screenshot 2024-03-25 100837](https://github.com/BBCWiki/IPos/assets/164161230/577e4003-8378-40da-9de1-2d64fdba58ad)

5. The following screen will be displayed, select `Install`.

![Profile Installed](https://github.com/BBCWiki/IPos/assets/164161230/730dce22-40c0-483e-bbf3-cab5d582b77a)

6. When prompted for authorization of certificates, press `Install`.

![Warning](https://github.com/BBCWiki/IPos/assets/164161230/05d1e243-5a00-4505-856c-96b78cdb3b84)

7. On the next message, select `Trust`.

![Remote Management](https://github.com/BBCWiki/IPos/assets/164161230/748e9c05-f2ec-4f11-9fbb-61cad659dca5)

8. You will see a screen indicating that the installation of the profile was successful, press `Done`.

![Profile Installed](https://github.com/BBCWiki/IPos/assets/164161230/4cc884f3-19a0-4b41-aeea-1f0edd1f709f)

9. You will be redirected to the www.mdmapple.bbctech.it website where you'll see that the iPad has been associated correctly.

![Screenshot 2024-03-25 101156](https://github.com/BBCWiki/IPos/assets/164161230/419a6efd-1ad6-49e0-b9f7-af59c211d380)


# How to install iPOS on IPad

10. When the previous steps have been completed it is necessary to send an email to helpdesk@bbctech.it, so that IT Support will remotely send you the IposVision APP. The following message will appear on the screen, press Install. 

![Screenshot 2024-03-25 101729](https://github.com/BBCWiki/IPos/assets/164161230/c993364f-a9f3-43fa-b916-104fbfb84331)

11. When the installation is finished you will see the icon to access iPOS 

![Screenshot 2024-03-25 101757](https://github.com/BBCWiki/IPos/assets/164161230/4416a295-8adc-424d-a586-412b0700c8f3)

12. At the first access to iPOS from IPAD you will see the following screen, you will be asked for an activation code to perform the automatic configuration. This code will be provided by IT BBC, if authorization is requested to access the position you must press `Allow`

![Screenshot 2024-03-25 101826](https://github.com/BBCWiki/IPos/assets/164161230/65819c63-7a18-40f6-864e-00aeb2feabff)

13. After entering the authentication code provided, you will see the following screen. The application is trying to configure the parameters by retrieving them from the master computer in Store.

![Screenshot 2024-03-25 101851](https://github.com/BBCWiki/IPos/assets/164161230/6a097f48-3058-47a3-aa83-22757293219c)

14. If the self-configuration procedure has been completed successfully you will see the following message 

![Screenshot 2024-03-25 101916](https://github.com/BBCWiki/IPos/assets/164161230/7b78be2f-ed82-47db-850c-a55422ba33c7)


# Configuration iPOS 

## How to Verify Functionality

Connect to IPOS using "iposadm" as the password, then press the `login` button. Finally, the menu will appear as shown in the image below:

![1625BCED-4A0E-49B0-B730-138CFC04ECA2](https://github.com/BBCWiki/IPos/assets/164161230/ce830c65-1579-4394-8859-74ddd7eb9b78)

After entering the data in the application interface click edit (password:7879) :

![33A3C9FB-47F0-4AAE-B9DE-E8BB639A3A99](https://github.com/BBCWiki/IPos/assets/164161230/f191acbe-2468-48b3-9dad-4caefc236cd9)

From menu select "Settings" to change the following data:

- Data Source: The database the application works on (the IP of the StoreServer PC in the store).
- StoreId: Store Id of the store.
- Cash Register: Default value is 1 (In case there are multiple cash registers in the store, it is incremented) and press save.

![Progetto senza titolo](https://github.com/BBCWiki/IPos/assets/164161230/7b9cb533-6d09-4e81-8657-8e16e01ea983)

In the final step, after authentication with the ID "admin" and the corresponding password.


