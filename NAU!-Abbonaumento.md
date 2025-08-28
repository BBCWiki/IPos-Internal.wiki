# NAU! Abbonaumento

#### POS Payment Types
2 new POS Payment Types will be created:
- one for the creating the financing
- one for using the generated voucher as a payment type

For the  first one, we will name it "ABBONAUMENTO", use the code "CR" and category "BANK".

<img width="575" height="370" alt="image" src="https://github.com/user-attachments/assets/9c90a7f8-843f-4e73-a470-482f060d57a8" />

For the second one, we will name it "BUONO ABBONAUMENTO", use the code "VCHFIN" and category "VOUCHER".

<img width="570" height="367" alt="image" src="https://github.com/user-attachments/assets/960f362e-970b-46ac-a351-29c6029836b7" />

## Configuring the Voucher Generators

For using the Abbonaumento feature, 2 types of Voucher Generators need to be created, one for each type of contract:
1. 12 Months-long contract
2. 24 Months-long contract

### Configuration of Voucher Generators and usage of financing.
The Voucher Generators will be Financial Gift Cards.
The Code of the Voucher Generators should be FIN12M for 12 Months and FIN24M for 24 Months.
The payment method of the vouchers will be "BUONO ABBONAUMENTO", the previously created POS Payment type.

<img width="679" height="790" alt="image" src="https://github.com/user-attachments/assets/ec230611-ad0e-4131-8cb6-d6d038771a1e" />

The Voucher Generators should be scalable, so they can be partially used.

<img width="647" height="439" alt="image" src="https://github.com/user-attachments/assets/3165c4ea-1c7c-4d06-a797-7f6ed01db259" />

### Using the feature

#### 1. Creating a contract
After the voucher generators are created, the user can sell, using the POS Module, from the vouchers menu, one of the 2 types of financing.

**⚠ A contact with fidelity card is required to be added BEFORE the adding of the financing in the shopping cart**

<img width="1159" height="751" alt="image" src="https://github.com/user-attachments/assets/106c5f38-b291-49b7-bd23-31b0467b6a02" />

The user will choose the type of contract and input its value. Then, when choosing the payment method, the user needs to select the first created payment type "ABBONAUMENTO", and input the first and last names of the contract owner, as well as the contract number, then complete the payment.

<img width="593" height="357" alt="image" src="https://github.com/user-attachments/assets/67604caf-eee1-4327-b671-97ae8c33692f" />

#### 2. Using the financing contract.

After the contact has been created, a Gift Card will be printed and can be used as payment for the financing. It can be used for a maximum of 4 work orders, and only 24 hours after it has been issued.

After a work order has been created and sent to the POS module for payment, the previously generated gift card can be used multiple times to pay the maximum 4 work orders created, by choosing the "BUONO ABBONAUMENTO" payment method and inputting its barcode.

### Configuration of On-Demand Report

#### Creating the report xlsx layout and stored procedure

2 files, an SQL stored procedure and the Excel layout of the report are located inside the folder \\\10.5.6.251\smb_truenas\Sviluppo\Projects\IPOS\Clients\NAU\Abbonaumento.

The .sql file will need to be executed on the NAU Headquarters which will create the procedure and send an UpdateCommand to the stores so it will be created there as well.
For the layout to be associated and seen on the On-Demand Reports, go in BackOffice -> Dynamic Reports -> Report Editor and add a new record.
Give it a name, select the newly created NAU.Report_Abbonaumento procedure as Stored Procedure and link the .xlsx file found in the previously mentioned folder as its Template file path (Load Template file), and associate it to its desired role.

<img width="1210" height="125" alt="image" src="https://github.com/user-attachments/assets/ec3ce3ad-e218-43f4-ba0e-eb8346ecde45" />
Then save, and the report is ready to be used from the On-Demand Reports menu.

<img width="989" height="391" alt="image" src="https://github.com/user-attachments/assets/cc413eb9-89e9-492f-b260-17ff2411b285" />