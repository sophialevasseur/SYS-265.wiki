# Installing a CA
## Make your -adm user an Enterprise Admin: 
1. In Server Manager, navigate to Tools -> Active Directory Users and Computers -> Users and then select your -adm
2. Go to the Member of tab and click add
3. Enter Enterprise Admin and click Check Names
4. Apply the changes and exit out

***
<img width="321" height="206" alt="image" src="https://github.com/user-attachments/assets/632f2421-4392-4304-be59-0bef2367466b" />

***

## Installation:
1. On the Server Manager dashboard, under Configure this local Server, click Add Roles and Features
2. Under the Server Selection tab, make sure you select ad01 and NOT mgmt01
3. Under the Server Roles tab, select Active Directory Certificate Services
  * This will add another tab called AD CS in the wizard
4. Click through and install

***
<img width="431" height="206" alt="image" src="https://github.com/user-attachments/assets/8ea52b7f-09e5-487b-af27-0cc0f57d3d50" />

***
<img width="449" height="251" alt="image" src="https://github.com/user-attachments/assets/5af81310-b058-4749-88b9-6d198c44aa14" />

***

## Configuring the Cert: 
1. On your dashboard, you should see a warning sign next to your flag signaling you to configure your new cert. Click it to bring you to a new wizard
    * Credentials- Enter your Enterprise Adm info with this format (DOMAIN\user.name-adm) -> (SOPHIA\sophia.levasseur-adm)
    * Role Services- select **Certification Authority**
    * Setup Type- Enterprise CA
    * CA Type- Root CA
    * Private Key- Create a new private key
    * Cryptography- Algorythm: SHA512 Key Length: 4096
    * CA Name- Sophia's Root CA
    * Validity Period- 7 years
    * Confirm the Configuration

***
<img width="647" height="318" alt="image" src="https://github.com/user-attachments/assets/f19f72a4-d6d3-440a-bf1f-ded83d545cea" />

***
<img width="738" height="464" alt="image" src="https://github.com/user-attachments/assets/25d14def-87fd-44a5-a0f8-7e0cb9a9e190" />

***

## Adding AD CS tools feature to mgmt01
1. On the Server Manager dashboard, under Configure this local Server, click Add Roles and Features\
    * Server Selection- mgmt01-sophia
    * Features- Active Directory Certificate Services Tool (look at screenshot for exact path)
    * Confirmation- Install

***
<img width="432" height="200" alt="image" src="https://github.com/user-attachments/assets/d36c6c48-032c-488a-a0b3-f66b404acc89" />

***

### Troubleshooting: 
  * Troubleshooting steps not listed in correct order but these were some of the commands I attempted:
  * My certificate was installed but the actual Certificate Services Windows service (CertSvc) was never installed or is corrupted
1. dism /online /get-features | findstr /i cert
2. dism /online /disable-feature /featurename:ADCS-Cert-Authority /remove
3. reboot
4. Get-WindowsFeature ADCS-Cert-Authority

***

1. In PowerShell remove the broken CA Role: 
  * `Uninstall-WindowsFeature ADCS-Cert-Authority`

2. DELETE leftover CA config
  * certutil -dsdel "Sophia's Root CA"

3. Delete local CA database + logs
  * Go to C:\Windows\System32\CertLog and delete everything inside

4. Remove leftover private keys
  * certutil -key
  * certutil -delkey "Sophia's Root CA"

5. Clean registry in regedit
  * HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\CertSvc
    * Delete this key if it still exists

6. Reboot.


4. Reconfigure the CA again by going to the Server Manager Dashboard, clicking the flag, and select the option to configure the CA

***
<img width="717" height="152" alt="image" src="https://github.com/user-attachments/assets/0c7566c3-3465-4fe9-934a-94a653fda9d6" />

***
### Success
* Here is where you should be at this point:

***
<img width="440" height="175" alt="image" src="https://github.com/user-attachments/assets/e7c35597-b395-40ca-b5c7-2afc59e0e639" />

***











