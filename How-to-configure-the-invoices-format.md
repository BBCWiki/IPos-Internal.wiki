# InvoiceNumberRules – Used to set the rules for progressives.

## Invoice Number Rules Table

| InvoiceNumberRuleId | DocumentType | IsLegalPerson | DeliveryRegion | ProgressiveName | InvoiceNumberFormat      | ProgressiveCharCount |
|---------------------|-------------|--------------|---------------|----------------|------------------------|----------------------|
| 1                 | SS          | NULL         | NULL          | Invoice        | {StoreCode}{Progressive} | NULL                 |
| 2                 | SR          | NULL         | NULL          | Invoice        | {StoreCode}{Progressive} | NULL                 |
| 3                 | PS          | NULL         | NULL          | Invoice        | {StoreCode}{Progressive} | NULL                 |
| 4                 | PR          | NULL         | NULL          | Invoice        | {StoreCode}{Progressive} | NULL                 |
| 5                 | TF          | NULL         | NULL          | Invoice        | {StoreCode}{Progressive} | NULL                 |

---

## Column Explanation (Columns marked with * are mandatory)

### **\*DocumentType**  
Specifies the type of sale, which can be:
- **SS** - ShippingInvoice  
- **SR** - ShippingInvoiceReturn  
- **PS** - POSSale  
- **PR** - POSReturn  
- **TF** - TaxFree  

### **IsLegalPerson**  
Specifies the type of person in case a different progressive is needed based on the type of person.

### **DeliveryRegion**  
Specifies the delivery destination. If the user wants different progressives based on the destination region, the values can be:
- **ICN** - IntraCountry  
- **IEU** - Intra EU  
- **EEU** - Extra EU  
- **NULL** - If the destination is not relevant  

### **\*ProgressiveName**  
Specifies the name (KeyTable) of the progressive from the **Progressives** table that we want to use.

### **\*InvoiceNumberFormat**  
Specifies the desired format:
- **{Progressive}** – Will be replaced by the respective Progressive number.  
- **{YY}** – Will be replaced by the last two digits of the current year.  
- **{YYYY}** – Will be replaced by the current year.  
- **{StoreCode}** – Will be replaced by the store code executing the transaction.  
- **{StoreId}** – Will be replaced by the store ID executing the transaction.  
- **{StoreExtCode}** – Will be replaced by the external code of the store executing the transaction.  

### **ProgressiveCharCount**  
Specifies the number of characters the progressive should have.
