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
5. Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools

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

## Root CA's Properties: 
1. Navigate to Server Manager -> Tools -> Certificate Authority and then right-click the CA to open the properties tab
2. Select Certificate 0 (Your root CA) and click View Certificate
3. Go to the **Details** tab, select **Copy to File...**, this will bring you to the Certificate Export Wizard
4. Wizard Selections: 
    * Export File Format -> DER encoded binary

    * Browse -> Sophia's Root CA

    * Select Finish

***
<img width="638" height="851" alt="image" src="https://github.com/user-attachments/assets/7d8df494-2a77-4d59-831c-7234577bf3e9" />

***
<img width="317" height="400" alt="image" src="https://github.com/user-attachments/assets/55d5a024-588f-4df0-8c62-e237d5278925" />

***
<img width="874" height="820" alt="image" src="https://github.com/user-attachments/assets/3a8c13b1-442e-494e-920a-14ca07a1ce57" />

***

### Deliverable 1: 
* Screenshot of Root CA’s certificate.

***
<img width="1243" height="809" alt="image" src="https://github.com/user-attachments/assets/63e04f8f-a58c-4200-84fa-ecaf10486dd5" />

***

# Installing a Sub-ordinate CA
1. We are going to start with adding the AD CS roles on MGMT01. Navigate to Server Manager -> Dashboard -> Add Roles and Features
2. Wizard selection Options: 
    * Before you begin -> next
  
    * Installation type -> role based (default)

    * Server Selection -> mgmt01

    * Server Roles -> **Active Directory Certificate Authority** & **Certification Authority Web Enrollment** (view screenshot for clarification of where it is)

    * Features -> Default

    * Confirmation -> Install

***
<img width="269" height="191" alt="image" src="https://github.com/user-attachments/assets/efb8f58a-9916-4cc5-b762-9eb29fc634da" />

***

## Configuring the AD CS 
1. On your Server Manager Dashboard, you click the notice for "post deployment configuration" under the flag.
2. Wizard Selection instructions: 
    * Credentials -> Enter credentials

    * Role Services -> **Certification Authority** & **Certification Authority Web Enrollment**

  * 
  

***
<img width="593" height="237" alt="image" src="https://github.com/user-attachments/assets/695b48a0-2886-4f70-8392-dc3a6d0436d8" />

***
<img width="1184" height="881" alt="image" src="https://github.com/user-attachments/assets/aa96ad77-c0bc-47d1-9f2a-0742c07932ce" />

***
<img width="1084" height="694" alt="image" src="https://github.com/user-attachments/assets/1ea0d08e-4e90-48b4-ae03-96044f60cec7" />

***
<img width="578" height="507" alt="image" src="https://github.com/user-attachments/assets/34fa0a78-fafb-40d6-b9df-0847635f2569" />

***

# Configuring Certs
* 

***
<img width="923" height="609" alt="image" src="https://github.com/user-attachments/assets/bd9a4345-cba4-4ba0-b65c-4ef9d395670e" />

***


***
<img width="1708" height="672" alt="image" src="https://github.com/user-attachments/assets/58b7c79f-e454-483f-bd7d-1730f8491cb7" />

***






