# Notes:
## **Chapter Four: Access Controls**

### **Introduction:**

* Security is fighting against: Access to information by unauthorized persons, Modification to information by unauthorized persons, and the Destruction of information by unauthorized persons.

* Access control is considered the most important aspect of information security and is an important pillar of information security.

* Access control has two components – authentication and authorization.

* **Authentication** is verifying the identity of a user or a host that is accessing the system or network resource. The goal is determining from where and how the resource is being accessed.

* **Authorization** is permitting or restricting access to the information based on the type of users and their roles – employee, contractor, administrator, or manager.

### **Confidentiality and Data Integrity**

* The integrity of the information/data is another important property that is protected through access controls.

* Integrity concerns the origin of the source of information and the correctness and completeness of the information. Unauthorized modification or destruction of information leads to loss of integrity.

* This leads to an important element of the overall guidance for information access at any organization – an Access Control Policy.

### **Who Can Access the Data?**

* Accessed by different types of users within an organization – the data owner, database administrator, data architect, and vendors.

* “data integrity” means to ensure that the data being entered into the database is accurate and consistent.

* The database designer/database administrator designs appropriate table structures, relations, and views and sets certain rules on them to ensure proper access to, and integrity of, data.

* There is no doubt that there are more definitions and meanings for “data integrity,” but they all mean the same thing – how or who accesses the information/data, and how information/data access can be protected and monitored.

*  Generating checksums, file integrity software, and encryption are types of protecting Data Integrity. 

* Checksum computes the sum of total digital data. This checksum is verified at both ends of the transmission. If there is no data integrity loss, then the checksum should be the same at both ends.

### **Access Control:**

* An access control is a security feature that controls access to systems and resources in the network. The goal of access control is to protect information from being lost, stolen, deleted, or modified either intentionally or accidentally by those who are not authorized to access it.

* Three Methods: 
> **Network Access** – _Users on a network can access all the resources on the network. Hence, network access also needs to be restricted, protected, and monitored. For example, users who can access the HR and finance department LAN can be restricted._

> **System Access** – _Users accessing the systems on the network. It can be one of the servers, printers, or any other shared device on the network. Access to these devices should be restricted, protected, and monitored continuously._

> **Data Access** – _Users constantly accessing data on the network resource. Users accessing and modifying files, documents, and databases. Any data that is being accessed should be restricted, protected, and monitored._

### **Authentication and Access Control Layers:**

* Access control provides limits on who can access which resources and what can be done about it. The user needs to be identified before he can be given access to the organizational information.

* Access must first be granted by administrative policies, then the technical controls, and finally, physical access.

![Screenshot_20230213_111900](https://user-images.githubusercontent.com/113251856/218512841-6d5621b4-51df-46b2-9b3d-2c82ad2d5066.png)

### **Discretionary Access Control (DAC):**

* The access control is based on the owner’s discretion. 

* The owner of the resource can decide to whom he/she should grant permission to access, and exactly what they are allowed to access.

* This is the most common model used in most of the file-sharing utilities both in the Microsoft operating system and in UNIX.

*  In DAC, permission is granted to those who need access and it is classified as a “need-to-know” access model.

### **Mandatory Access Control (MAC)**

* Usually a group or a set of people are provided access based on the clearance given to a specific level of access depending on the classification of information/data.

* People with a higher status don't mean they will be granted access without any restriction. In such a system, they are required to access the documents or information only on a “need-to-know” or a “need-to-use” basis to fulfill their job-related responsibilities.

* Model implemented in government organizations where the access depends on the sensitivity of the documents (secret, top secret, etc.), and the responsibilities of the individuals who are working on the project are clearly defined.

![Screenshot_20230213_112539](https://user-images.githubusercontent.com/113251856/218514380-2941bbe5-6d4d-4b2b-ae05-90690337794a.png)

### **Role-Based Access Control (RBAC):**

* 

### **Attribute-Based Access Control (ABAC):**

### **Chapter Summary:**