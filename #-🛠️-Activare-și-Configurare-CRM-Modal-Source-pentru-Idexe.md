Pentru a activa și configura integrarea cu **CRM Modal Source** în contextul clientului **Idexe**, urmează pașii de mai jos:

---

## 🔹 1. Crearea tipului de card de fidelitate

Creează un nou **Fidelity Card Type** cu următoarele setări:

| Proprietate                     | Valoare                          |
|---------------------------------|----------------------------------|
| **Nume**                        | Loyality Idexe                   |
| **Prefix**                      | 801                              |
| **Repository Type**             | ModalSource                      |
| **Spend Amount For Point**      | 1                                |
| **Discounted Items Multiplier** | 0.5                              |

➡️ După creare, **asociază cardurile de fidelitate** ale clienților la acest tip de card.

---

## 🔹 2. Activarea engine-ului potrivit

Setează următorii parametri:

- `IsModalSourceFidelityEnabled = true`  
  > Activează utilizarea clasei `ModalSourceFidelityEngine`

- `DefaultVoucherEngineRepository = MDS`  
  > Setează repository-ul default pentru `VoucherGenerator`

---

## 🔹 3. Crearea `VoucherGenerator`-elor

Creează câte un `VoucherGenerator` pentru fiecare valoare de voucher.

### ✅ Formatul prefixului:
- `MDS5` – pentru vouchere valorice
- `MDS10%`, `MDS15%` – pentru vouchere procentuale


- Setează `Discount Percentage` – pentru vouchere procentuale
- Setează `Discount Valoric` – pentru vouchere valorice
- În tabul **Redemption**:
  - Bifează `Validity Period = Specified by a promotion or redemption`
- `Cumulativ = false` – pentru vouchere procentuale
- `Cumulativ = true`  – pentru vouchere valorice

---

## 🔹 4. Crearea promoțiilor pentru fiecare voucher

Fiecare `VoucherGenerator` trebuie asociat unei promoții cu următoarele setări:

| Setare                      | Valoare                                |
|-----------------------------|----------------------------------------|
| **Effect Category**         | Utilizzo buono                         |
| **Effect Voucher Generator**| Selectează generatorul respectiv       |
| **Promo Type**              | Saldi                                  |
| **Card Type**               | Loyality Idexe *(creează-l dacă lipsește)* |
| **Minimum Trigger Value**   | 30  – pentru vouchere valorice          |
| **Contains All Products**   | true                                   |
| **Apply Effect Multiple Times** | true   – pentru vouchere valorice      |

---

## 🔹 5. Activarea popup-ului de vouchere la scanare card

Pentru a deschide automat popup-ul cu vouchere atunci când se scanează cardul de fidelitate:

- `PosShowVouchersPopup = true`
