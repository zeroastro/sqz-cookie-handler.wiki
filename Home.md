# SQZ Cookie Handler
This utility is a simple yet useful PHP Cookie Handler which uses the OpenSSL extension to perform data encryption/decryption.

SQZ Cookie Handler is composed by two components:

- Cookie: This class represents a single Cookie
- CookieHandler: This class is the Cookie Manager

Creating a single Cookie objecy won't save anything into the Storage. To perform this operation you'll need the CookieHandler object. Each Cookie will be stored as a JSON string containing all the fields of the cookie. Thanks to this, fartherbeare able to get all the informations about the cookie (expiration, domain, etc). 

It is recommended to use the encryption.