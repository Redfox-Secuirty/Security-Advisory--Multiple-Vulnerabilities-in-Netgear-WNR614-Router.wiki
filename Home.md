# **Overview**

Our security analysis has uncovered multiple vulnerabilities in the Netgear WNR614 router. The Netgear WNR614 Router is renowned for its dependable performance, reliable connectivity, and intuitive user interface. The identified vulnerabilities present risks of security protocol circumvention and unauthorized retrieval of sensitive data by local entities. Furthermore, it is important to note that the WNR614 N300 model has reached its End of Service (EOS) in 2021.

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/c60db01c-a51e-4f67-a3f8-309e110d9e1a)

## **Affected Version**

The router variant impacted is the Netgear WNR614 JNR1010V2 N300, with the firmware iteration V1.1.0.54_1.0.1.

**1. Improper Authentication / Broken Access Control ([CVE-2024-36787](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-36787))**

**Description:**

An issue in Netgear WNR614 JNR1010V2 N300-V1.1.0.54_1.0.1 allows attackers to bypass authentication and access the administrative interface via unspecified vectors.

**Impact:**

Poor authentication protocols allowing insecure passwords pose a severe threat to network security, necessitating immediate and decisive action to stop unauthorized access and protect network operations and sensitive data.

**Mitigation:**

> * Immediately disable remote management to minimize the risk of unauthorized access.

> * Use strong, complex passwords and change them regularly.

> * Establish network segmentation to separate your router from vital systems.

**POC:**

The Netgear WNR614 router’s weak authentication, allowing Base64 credential cracking, poses a serious security risk.

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/b087eb4c-a932-4c85-9948-e35dd1f84cd1)

`Figure: Improper Authentication`

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/137b28b7-ea25-4c97-ab73-99be34d429de)

`Figure: Broken Access` 

**2. Cookie Without HTTPOnly / Secure Flag Set ([CVE-2024-36788](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-36788))**

**Description:** 

Netgear WNR614 JNR1010V2 N300-V1.1.0.54_1.0.1 does not properly set the HTTPOnly flag for cookies. This allows attackers to possibly intercept and access sensitive communications between the router and connected devices.

**Impact:**

The Netgear WNR614 router’s improper “HTTPOnly” cookie flag setting exposes critical data to potential interception, posing a substantial risk of unauthorized network access and compromise.

**Mitigation:**

> * Manually configure the router to use HTTPS for all communications.

> * Use browser security features and extensions that enforce HTTPS connections.

**POC:**

Due to not setting the “HTTPOnly” flag, this vulnerability risks sensitive data exposure through unencrypted channels, enabling attackers to potentially hijack sessions and compromise the network.

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/5c162264-3960-4bc6-87af-6c53f4b19dc1)

`Figure: Cookie Without HTTPOnly Flag Set` 

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/b158ff20-3ab1-4cf5-9a08-49f29f69d2cd)

`Figure: Cookie Without Secure Flag Set` 

**3. Password Policy Bypass ([CVE-2024-36789](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-36789))**

**Description:**
 
An issue in Netgear WNR614 JNR1010V2/N300-V1.1.0.54_1.0.1 allows attackers to create passwords that do not conform to defined security standards

**Impact:**

Netgear WNR614 router vulnerability allows insecure passwords, risking unauthorized access, network manipulation, and potential data exposure.

**Mitigation:**

> * Implement a strong password policy and enforce it rigorously.

> * Use third-party security software to manage and enforce password policies.

> * Regularly audit passwords and access controls.

**POC:**

Users can bypass Netgear's password policies by setting a single-digit password on the WNR614 router.

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/4107968a-8aa4-490e-9032-2faa471fe7cd)

`Figure: Password Policy Bypass` 

**4. Password Storage in Plaintext / Incorrect Access Control / Cleartext Storage of Sensitive Information / Information Disclosure ([CVE-2024-36790]**
**(https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-36790))**

**Description:**
 
Netgear WNR614 JNR1010V2/N300-V1.1.0.54_1.0.1 was discovered to store credentials in plaintext.

**Impact:**

NETGEAR WNR614 router stores sensitive authentication credentials in cleartext, risking unauthorized access, router manipulation, and potential data exposure. Immediate action is essential for remediation. 

**Mitigation:**

> * Use encryption to protect stored credentials.

> * Periodically change passwords and monitor for unauthorized access.

**POC:**

NETGEAR routers’ practice of storing WiFi credentials in cleartext within their firmware or database creates a vulnerability that, if exploited through unauthorized access, could lead to network manipulation and unauthorized entry.

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/49f689e8-fc12-4946-a345-149512f6fd53)

`Figure: Password Storage in Plaintext` 

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/b6ab3d14-90ef-4c14-ad3a-a7017146a9a8)

`Figure: Incorrect Access Control` 

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/60db2b8b-5a90-4b3d-807c-57b0f198e44f)

`Figure: Cleartext Storage of Sensitive Information`

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/36c23304-a344-418a-87f8-cabe56c0b51c)

`Figure: Information Disclosure`  

**5. WPS PIN Exposure ([CVE-2024-36792](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-36792))**

**Description:**

An issue in the implementation of the WPS in Netgear WNR614 JNR1010V2/N300-V1.1.0.54_1.0.1 allows attackers to gain access to the router's pin.

**Impact:**

NETGEAR WNR614 router stores sensitive authentication credentials in cleartext, risking unauthorized access, router manipulation, and potential data exposure. Immediate action is essential for remediation.
 
**Mitigation:**

> * Disable WPS functionality to prevent this attack vector.

> * Use WPA3 for better security if supported.

> * Regularly monitor and disable the WPS setting.

**POC:**

NETGEAR routers flawed WPS implementation creates a security loophole that could lead to unauthorized network access and setting manipulation.

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/0eb3f43e-84a6-4d5f-a409-d7ad8c57b348)

`Figure: WPS PIN Exposure` 

**6. Insecure Permissions ([CVE-2024-36795](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-36795))**

**Description:**

Insecure permissions in Netgear WNR614 JNR1010V2/N300-V1.1.0.54_1.0.1 allows attackers to access URLs and directories embedded within the firmware via unspecified vectors.

**Impact:**

The unencrypted storage of sensitive data, like mail server credentials, in NETGEAR router firmware, significantly heightens the risk of unauthorized network access.

**Mitigation:**

> * Implement access control measures in order to restrict access to the router's administrative interface.

> * Encrypt sensitive data stored on the router.

**POC:**

Exploiting these vulnerabilities could allow attackers to access sensitive data and control router settings, threatening network security and necessitating urgent protective measures.

![image](https://github.com/Redfox-Secuirty/Security-Advisory--Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/1137b443-1d9a-48a7-bb72-e4ec5f47c106)

`Figure: Insecure Permissions`
 
### **TL;DR**

Given that the Netgear WNR614 N300 router has reached its End of Service, it is recommended to replace the router with a model that is actively supported and maintained by the manufacturer. In the interim, users should apply the mitigation outlined above to secure their networks against potential exploits.
[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

Join us on our journey of growth and development by signing up for our comprehensive [courses](https://academy.redfoxsec.com/).