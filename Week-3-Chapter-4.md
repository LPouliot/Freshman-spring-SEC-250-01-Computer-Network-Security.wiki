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

* Access control is granted based on the roles and responsibilities of an individual working in the organization, that is, on a “need-to-do” or a “need-to-use”

* A customer service representative might require access to payment status, shipping details, or previous order history, in order to assist customers and may have “read” only access to such data as he is not required to modify these.

* An RBAC is the best system for a company that has a high employee turnover.

![Screenshot_20230213_112849](https://user-images.githubusercontent.com/113251856/218515153-df4b98a2-c944-4080-9eb4-1b9f7bdcd24b.png)

### **Attribute-Based Access Control (ABAC):**

* Access can be granted using attributes – subject attributes like identity, roles; object attributes like device name, file, record, table, applications, programs, and network; environment conditions like location, and time. 

* When the role assigned to a subject is used as the single attribute to control access.

* An Attribute Based Access Control (ABAC) provides access on the basis of multiple attributes.

* “an access control method where subject requests to perform operations on objects are granted or denied based on assigned attributes of the subject, assigned attributes of the object, environmental conditions, and a set of policies that are specified in terms of those attributes and conditions.”

* ABAC can dynamically check for various rules based on the subjects, objects, and other attributes specified and decide on granting access depending on a set of rules or policies specified in terms of those attributes and conditions.

* Operations can be read, written, deleted, modified, edited, and executed. ABAC allows policies, subjects, or objects to be created and managed separately yet relating them dynamically during the granting of access.

* ABAC is not as simple and straight forward to implement. It is complex but very useful in providing better access controls. Some examples of ABAC are: Extensible Access Control Markup Language (XACML) and the Next Generation Access Control standard

![image](https://user-images.githubusercontent.com/113251856/218515697-fbccdc64-c874-4b5b-8b54-0bc0a4cd2ad0.png)

### **Chapter Summary:**

* We examined what authentication and authorization mean. We explored the importance of access controls and the need for an access control in the context of confidentiality and integrity requirements.

* We described the different access control types like network access, system access, and data access. Furthermore, we specified the three layers of access controls: administrative layer, technical (logical) layer, and the physical layer. Each of these layers serve as important mechanisms to control access to valuable information. Then, important access control methods like Discretionary Access Control (DAC), Mandatory Access Control (MAC), Role Based Access Control (RBAC), and Attribute Based Access Control (ABAC) were explored. Where required, the pros and cons of these are explained.

* We discussed how the effective access controls can be implemented technically. Access Control Lists, AAA Framework, RADIUS and TACAS+, LDAP and Active Directory, and the IDAM Framework were explained in detail with supporting diagrams. Single Sign-On (SSO) as an important component of IDAM Framework was also explained.

### **Citation:**

Apress. “CHAPTER 4 Access Controls.” Champlain College Library, 2014, https://learning-oreilly-com.cobalt.champlain.edu/library/view/the-infosec-handbook/9781430263838/9781430263821_Ch04.xhtml#Sec38. 