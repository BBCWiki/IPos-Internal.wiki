# Istruzioni per l'Aggiornamento dell'Applicazione con MageUI

1. Apri **MageUI.exe**
   - For PC with VS:
     ```
     C:\Program Files (x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.8 Tools\mageui.exe
     ```
   - For other PCs: 
     
     Download from Internet 

2. **Edit customer's Deployment Manifest**
   - pen deployment manifest specific for the environment to Update: Ipos-<Customer>-<Environment>.application (with Drag and drop on MageUI)

3. ** Save and sign with certificate **
   - Press CTRL-S to Save. In the SigninOptions press "..." and select the certificate "StorEvoShopXXXXXX.pfx" found in the release root

4. **Update Application Manifest**
   - Vai alla lista *[Riferimento Applicazione]* e seleziona "Seleziona Manifesto". 
   - Scegli il *Ipos.exe.manifest* dalla cartella relativa alla versione da aggiornare
   - Vai alla lista *[Nome]* e aggiorna la Versione in Generale impostando la versione da installare (vedi nel Riferimento Applicazione)

5. **Salva e Rifirma** (Stesso procedimento del Passaggio 3)

**(Opzionale) Esegui l'Installazione**
   - Apri e chiudi **IPOS** 2 volte e controlla che la versione sia aggiornata
