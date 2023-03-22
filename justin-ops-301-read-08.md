## RADIUS Authentication

[freeradius](https://wiki.freeradius.org/guide/Concepts)

[authmeth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)

[defense](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)

[radius](https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/)

[kerbos](https://www.professormesser.com/security-plus/sy0-401/kerberos-2/)

### Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
-The three A's in AAA (Authentication, Authorization, and Accounting) are the fundamental principles used by computer systems to control access and monitor user activity.
### What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
-If the ACS server fails to authenticate a user during AAA implementation, the administrator should investigate the cause of the failure. It could be due to an incorrect username or password, a network issue, or a problem with the ACS server itself. The administrator should review the server logs and troubleshoot the issue until it's resolved.
### What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
-The NAS (Network Access Server) acts as a gateway between the user and the ACS server in AAA implementation. Its role is to receive user authentication requests, forward them to the ACS server for verification, and then grant or deny access based on the server's response. 

### What are the benefits of using RADIUS for authentication and authorization?
-Centralized management: RADIUS allows for centralized management of user credentials, which makes it easier to manage and maintain user accounts across multiple network devices.

-Improved security: RADIUS uses strong authentication methods such as two-factor authentication, which helps to prevent unauthorized access to the network. It also provides encryption for transmitting sensitive user data, such as passwords, over the network.

-Flexible authentication: RADIUS can be used with a variety of authentication methods, including LDAP, Active Directory, and token-based authentication systems.

-Accountability: RADIUS provides accounting information for network usage, which can help with tracking and auditing network usage for compliance and security purposes.

### What is RADIUS and what does it stand for?
-RADIUS stands for Remote Authentication Dial-In User Service. It is a networking protocol that provides centralized authentication, authorization, and accounting (AAA) management for users who connect and use a network service, such as Wi-Fi or virtual private network (VPN). 

### Research: What encryption algorithms does RADIUS use?
-RADIUS supports a variety of encryption algorithms, including Message Digest 5 (MD5) and Secure Hash Algorithm 1 (SHA-1) for hashing passwords, and Triple Data Encryption Standard (3DES) and Advanced Encryption Standard (AES) for encrypting user data during transmission. However, the specific encryption algorithms used by RADIUS can depend on the implementation and configuration of the server and client devices.

