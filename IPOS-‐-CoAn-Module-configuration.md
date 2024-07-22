## Creating permission

Define the permission for the CoAn (Analytic Accounting) module by executing the following query on the server in SQL Server Management Studio:

`insert into SecuritySystemPermissions (OID, Name, Description, CategoryId)
	values (NEWID(), 'navBarItemAnalyticAccountability', 'Accounting --> Analytic Accounting', 3)`

The permission can be associated then to the desired user roles which need to use the module.

After this has been done, (re)start IPOS and the Analytic Accounting (Contabilità Analitica) module will be available under the Accounting (Contabilità) menu inside Back Office.

![image](https://github.com/user-attachments/assets/f85b96ba-7108-4d29-8614-4137ba0585dc)

## Configuring data

From here, the user can define Accounts, Cost Revenue Centers and Accounting Movements. Budget Accounting Movements can also be imported from an excel file.

### Defining Accounts 

By selecting **_Chart of Accounts (Piano Conti)_**, the user can create Accounts on 3 levels: Master, Account and SubAccount.

![image](https://github.com/user-attachments/assets/37d51923-0ce5-4b22-9c61-6a447a382db8)

The accounts will be created under the company selected on the main page.

![image](https://github.com/user-attachments/assets/76962083-6793-41bf-ac97-5c7b3e5d3534)

The user can add, edit or remove accounts.

### Defining Cost Revenue Centers

Under the **_Cost Revenue Centers (Centri di Costo)_** the user can also add, remove or edit currently existing Cost Centers.

![image](https://github.com/user-attachments/assets/c9b69a34-3dec-45a6-822b-9635a8527e57)

The Cost Revenue Centers will be as well created under the company selected on the main page.

![image](https://github.com/user-attachments/assets/546f7392-88ed-4218-b110-774d448224f3)

### Creating movements

Accounting Movements can be created, edited or removed as well, by entering on the **_Accounting Movements (Movimenti Contabili)_**. Movements of the type Budget (BDG) can also be massively imported through an Excel file (similar to the process of Import Products), by selecting **_Import Budget_**.
