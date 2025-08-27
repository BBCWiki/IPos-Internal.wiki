# NAU! Abbonaumento

## Configuring the Voucher Generators

For using the Abbonaumento feature, 2 types of Voucher Generators need to be created, one for each type of contract:
1. 12 Months-long contract
2. 24 Months-long contract

### Configuration of Voucher Generators and usage of financing.
The Voucher Generators will be of type Multi-Uso (Economic Gift Card, with Financial Redemption Type). A product needs to be created for each one of them.
The Code of the Voucher Generators should start with "FIN", as all the code after the "FIN" will be exported as the Contract Type (in this case 12M for 12 Months and 24M for 24 Months). The respective product should be associated with each one of them.
The payment method of the vouchers will be "GIFT CARD".

<img width="679" height="789" alt="image" src="https://github.com/user-attachments/assets/f1c9d528-7708-4364-8d40-db8662e446d9" />

The Voucher Generators should be scalable, so they can be partially used.

<img width="647" height="439" alt="image" src="https://github.com/user-attachments/assets/3165c4ea-1c7c-4d06-a797-7f6ed01db259" />

Also, the Financing (Finanziamento) payment method should be enabled in order to use this feature.

### Using the feature

#### 1. Creating a contract
After the voucher generators are created, the user can sell, using the POS Module, from the vouchers menu, one of the 2 types of financing.

**⚠ A contact with fidelity card is required to be added BEFORE the adding of the financing in the shopping cart**

<img width="1159" height="751" alt="image" src="https://github.com/user-attachments/assets/106c5f38-b291-49b7-bd23-31b0467b6a02" />

The user will choose the type of contract and input its value. Then, when choosing the payment method, the user needs to select Financing ("FINANZIAMENTO"), and input the first and last names of the contract owner, as well as the contract number, then complete the payment.

<img width="593" height="357" alt="image" src="https://github.com/user-attachments/assets/67604caf-eee1-4327-b671-97ae8c33692f" />

#### 2. Using the financing contract.

After the contact has been created, a Gift Card will be printed and can be used as payment for the financing. It can be used for a maximum of 4 work orders, and only 24 hours after it has been issued.

After a work order has been created and sent to the POS module for payment, the previously generated gift card can be used multiple times to pay the maximum 4 work orders created, by choosing the "BUONI" payment method and inputting its barcode.

### Configuration of On-Demand Report

#### Creating the report xlsx layout and stored procedure

2 files, an SQL stored procedure and the Excel layout of the report are located inside the folder \\\10.5.6.251\smb_truenas\Sviluppo\Projects\IPOS\Clients\NAU\Abbonaumento.

The .sql file will need to be executed on the NAU Headquarters which will create the procedure and send an UpdateCommand to the stores so it will be created there as well.
For the layout to be associated and seen on the On-Demand Reports, go in BackOffice -> Dynamic Reports -> Report Editor and add a new record.
Give it a name, select the newly created NAU.Report_Abbonaumento procedure as Stored Procedure and link the .xlsx file found in the previously mentioned folder as its Template file path (Load Template file), and associate it to its desired role.

<img width="1210" height="125" alt="image" src="https://github.com/user-attachments/assets/ec3ce3ad-e218-43f4-ba0e-eb8346ecde45" />
Then save, and the report is ready to be used from the On-Demand Reports menu.

<img width="989" height="391" alt="image" src="https://github.com/user-attachments/assets/cc413eb9-89e9-492f-b260-17ff2411b285" />

#### Altering the GAMMA view for export

Inside the previously mentioned folder, there is another folder named GAMMA. Inside it you will find a SQL script which will change the way we export these payments using the new financing gift cards to export as payment type code "ABBONAUMENTO". Just open it and execute it in the Headquarters server.

<img width="622" height="98" alt="image" src="https://github.com/user-attachments/assets/37ee0536-e858-45f6-bb6a-9d69e41c4ed5" />
