Research Questions
1. What is asymmetric encryption (public/private key) and how does it work in
the context of GPG?
Asymmetric encryption is an encryption method that uses two different keys, a public key
and a private key, to encrypt and decrypt data. It is generally considered more secure,
though less efficient, than symmetric encryption. Badman, A (2023)
GPG employs a combination of symmetric and asymmetric encryption techniques.
Symmetric encryption uses the same key for both encryption and decryption, while
asymmetric encryption involves a pair of keys: a public key and a private key. You can
share your public key with anyone, but you must keep your private key secure. (Coinmetro)
2.- Compare ProtonMail, Gmail, and Outlook in terms of:
(a) encryption at rest
(b) encryption in transit,
(c) end-to-end encryption
(d) provider privacy policies and data access
(e) legal jurisdiction.
a.- With Proton&#39;s encryption at rest, you control the key to your personal and private
information. Only you can access it. Only you can share it. Gmail encrypts data on its
servers, meaning they can access your information. Outlook is practically the same, as they
store information on servers and can access it. Therefore, if we prefer more security, using
ProtonMail is the better option.

b.- Data encryption in transit protects information as it moves between two points. This
includes data transmission between users and servers, between applications, or between
devices connected to a network. Wwwatcher (2023)
In general, the three types of email, namely Gmail, Outlook, and Mailvelope, use TLS
technology to protect emails during transmission over the Internet, offering a high level of
security against interception.
c.- End-to-end encryption (E2EE) is a secure communication process that encrypts data
before transferring it to another endpoint. The data remains encrypted in transit and is
decrypted on the recipient&#39;s device. Messaging applications, SMS, and other
communication services rely on E2EE to protect messages from unauthorized access.(IBM)
ProtonMail is the only one of the three services that offers native end-to-end encryption,
ensuring that only the sender and recipient can access the message content. In contrast,
Gmail and Outlook do not include this feature by default, meaning the provider can access
emails, reducing the level of privacy.
d.- This point discusses whether the provider can read emails, analyze the information, and
deliver this data to third parties. Proton Mail uses zero-access encryption, so it cannot fill
emails or use them for any other purpose. Gmail can access the content to implement
improvements and can also send our data with certain legal limitations. On the other hand,
Outlook is basically similar to Gmail since it has access to the same advantages.

e.- ProtonMail is based in Switzerland, which allows it to offer a higher level of legal
protection thanks to its strict privacy laws. In contrast, Gmail and Outlook operate under
the jurisdiction of the United States, where laws allow government access to data, thus
reducing user privacy.
3. What is the PKI model based on certification authorities (CAs) and list 2
advantages and 2 disadvantages compared to the Web of Trust?
Public key infrastructure (PKI) is a security framework that uses cryptographic key pairs
and digital certificates to authenticate identities, encrypt data, and protect digital
communications. It is the backbone of secure email, online banking, cloud platforms, and
virtually all trusted digital interactions.
PKI is an essential part of data security, as it creates the layer of trust that underpins secure
interactions across critical enterprise systems, devices, and data. (Entrust)
Advantages
Secure Communications
Secure digital communications are fundamental to protecting sensitive data. They establish
information integrity to maintain trust in digital interactions and mitigate the risk of data
breaches. Callan, T (2024)
Data Integrity
Data integrity means that information shared between entities remains accurate, unaltered,
and reliable throughout its lifecycle. Ensuring data integrity protects against financial
losses, reputational damage, or misinformation. Callan, T (2024)

Disadvantages
It requires backups in case of data loss.
Without a backup system, data can be permanently lost. Furthermore, if a service
interruption occurs, the recovery process will be more costly and complex. Monton, A (n.d)
Maintenance
Companies that deploy software on their own premises are responsible for the ongoing
costs of server hardware, energy consumption, and space. Monton, A (n.d)
4.- Research the EU General Data Protection Regulation (GDPR) and Ecuador&#39;s Organic
Law on Personal Data Protection. What rights do they grant citizens regarding email and
digital surveillance? (Create a comparative table)

Categoría GDPR (Unión Europea) LOPDP (Ecuador)

Base Legal
Principal

Reglamento (UE) 2016/679 y
Directiva ePrivacy.

Ley Orgánica de Protección de
Datos Personales (2021).

Correo:
Marketing /
Spam

Opt-in obligatorio: Se requiere
consentimiento explícito y
previo para enviar correos
comerciales.

Consentimiento previo: El
tratamiento para fines comerciales
requiere la voluntad libre y
específica del titular (Art. 7 y 12).

Correo:
Derecho al
Olvido

Derecho de Supresión: Puedes
exigir que borren tu correo de
sus bases de datos si ya no hay
base legal (Art. 17).

Derecho de Eliminación: El
ciudadano puede solicitar la
supresión de su correo si el
tratamiento es ilícito o el
consentimiento fue revocado (Art.
15).

Vigilancia:
Intercepción

Prohíbe la escucha,
almacenamiento o vigilancia de

El derecho a la Confidencialidad
impide el acceso o difusión de

comunicaciones sin
consentimiento, salvo seguridad
nacional.

datos sin autorización del titular o
mandato de ley (Art. 10).

Vigilancia:
Seguridad

Exige cifrado
(pseudonimización) y
notificación de brechas de
seguridad en máximo 72 horas.

Exige medidas técnicas y
organizativas para evitar accesos
no autorizados. Notificación de
brechas en máximo 2 a 5 días (Art.
20).

Decisiones
Automatizadas

Derecho a no ser objeto de
perfiles o decisiones 100%
algorítmicas que afecten
jurídicamente (Art. 22).

Derecho a la impugnación:
Tienes derecho a no ser sujeto de
decisiones basadas en valoraciones
automatizadas (Art. 19).

Derecho
Distintivo

Portabilidad: Derecho a llevar
tus correos/datos de un
proveedor a otro en formato
estructurado.

Educación Digital: Derecho al
acceso y disponibilidad de
conocimiento sobre el uso seguro
de medios digitales (Art. 25).

Note: References in the bibliography

5.- What is email metadata? Why doesn&#39;t content encryption protect metadata, and
what are the privacy implications?

Email metadata reveals your location, communication patterns, and relationships even
when messages are encrypted. This invisible data has become a surveillance tool for
advertisers, attackers, and organizations. Bodekaer, M (2025)
While encryption protects the message content, metadata is data about the data (who, when,
where, and how you say it) that must remain visible for network routing and management.
Metadata poses a significant privacy risk, as it allows for the identification of relationships,
the analysis of behavioral patterns, and digital surveillance without accessing the message
content. This demonstrates that content encryption alone is insufficient to guarantee
complete privacy in email. SecureMac (2024)

References

Badman, A. (2023). ¿Qué es el cifrado asimétrico? IBM. Retrieved April 5, 2026, from
https://www.ibm.com/es-es/think/topics/asymmetric-encryption
Bodekaer, M. (2025, October 31). Metadatos de correo electrónico y privacidad: Guía 2026.
Mailbird. Retrieved April 5, 2026, from https://www.getmailbird.com/es/como-los-
metadatos-de-correo-electronico-comprometen-tu-privacidad/
Callan, T. (2024). Fortaleciendo la seguridad Zero Trust con PKI. Retrieved abril 5, 2026, from
https://www.sectigo.com/es/blog/fortaleciendo-zero-trust-pki
Coinmetro. (n.d.). Cifrado GPG. Coinmetro. Retrieved April 5, 2026, from
https://coinmetro.com/es-es/glossary/gpg-encryption
Infraestructura de clave pública (PKI): Qué es y cómo funciona. (n.d.). Entrust. Retrieved April 5,
2026, from https://www.entrust.com/es/resources/learn/what-is-pki
LEY ORGÁNICA DE PROTECCIÓN DE DATOS PERSONALES. (2021, May 26). Corporación
Nacional de Finanzas Populares y Solidarias – CONAFIPS. Retrieved April 5, 2026, from
https://www.finanzaspopulares.gob.ec/wp-
content/uploads/2021/07/ley_organica_de_proteccion_de_datos_personales.pdf
Monton, A. (n.d.). Ventajas y desventajas de la infraestructura de clave pública (PKI) local.
Retrieved abril 5, 2026, from https://www.globalsign.com/en/blog/pros-and-cons-premise-
pki-infrastructure
Proton. (n.d.). Información sobre el cumplimiento de la ley. Retrieved abril 5, 2026, from
https://proton.me/es-419/legal/law-enforcement
Proton. (n.d.). Protege tu privacidad con el cifrado de acceso cero. Retrieved abril 5, 2026, from
https://proton.me/es-es/security/zero-access-encryption?
¿Qué es el cifrado de extremo a extremo? (n.d.). IBM. Retrieved April 5, 2026, from
https://www.ibm.com/es-es/think/topics/end-to-end-encryption

SecureMac. (2024, April 17). Metadata: A Beginner Guide to Privacy and Utility. SecureMac.
Retrieved April 5, 2026, from https://www.securemac.com/news/metadata-a-beginner-
guide-to-privacy-and-utility
What is GDPR, the EU&#39;s new data protection law? - GDPR.eu. (n.d.). GDPR compliance.
Retrieved April 5, 2026, from https://gdpr.eu/what-is-gdpr/
Wwwatcher. (2023). Cifrado de datos en tránsito y en reposo: qué usar y cuándo. Retrieved abril
5, 2026, from https://www.wwatcher.com/blog/cifrado-de-datos-en-transito-y-en-reposo-
que-usar-y-
cuando#:~:text=%C2%BFQu%C3%A9%20es%20el%20cifrado%20de%20datos%20en%2
0tr%C3%A1nsito%3F,dispositivos%20conectados%20a%20una%20red.
