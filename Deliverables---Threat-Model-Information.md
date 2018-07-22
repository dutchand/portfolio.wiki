External dependencies are items external to the code of the application that may pose a threat to the application.

Entry points define the interfaces through which potential attackers can interact with the application or supply it with data. In order for a potential attacker to attack an application, entry points must exist.

Assets - The system must have something that the attacker is interested in; these items/areas of interest are defined as assets. Assets are essentially threat targets, i.e. they are the reason threats will exist.

Trust levels represent the access rights that the application will grant to external entities. The trust levels are cross referenced with the entry points and assets. 


Threat Categorization - The first step in the determination of threats is adopting a threat categorization. A threat categorization provides a set of threat categories with corresponding examples so that threats can be systematically identified in the application in a structured and repeatable manner.


STRIDE - A threat categorization such as STRIDE is useful in the identification of threats by classifying attacker goals (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege.)


Security Controls - Once the basic threat agents and business impacts are understood, the security manager should try to identify the set of controls that could prevent these threat agents. 

Authentication,
Authorization,
Cookie Management,
Data/Input Validation,
Error Handling/Information leakage,
Logging/Auditing,
Cryptography,
Secure Code Environment,
Session Management.


