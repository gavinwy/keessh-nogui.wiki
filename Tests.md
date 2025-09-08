# /tests KeePass Databases

The databases in the /tests subdirectory were made for use in automated tests. The standard password for all of them is `password`. The password hashing settings have been chosen to be deliberately weak, to speed up testing. Those settings shouldn't be used for your actual database. The specific purposes and other information about each database are documented as follows.

## test0.kdbx

A bare minimum version 4 database, with no entries. Its purpose is to test the bare minimum functionality of database reading and decrypting. Password is `password`. Hashing is AES-KDF with 1 round. Format is KDBXv4. Database made with KeePass 2.59 on Windows 11. 

## wrong_settings_encoding.kdbx

Contains one entry with attached KeeAgent settings files. All of them have an XML declaration of `ENCODING="UTF-16"` however only `utf-16.settings` is actually UTF-16. The attached files are named by their actual encoding, without regard to the XML declaration. This file's purpose is to test that KeeAgent settings files are being parsed as expected. Password is `password`. Hashing is AES-KDF with 1 round. Format is KDBXv4. Database made with KeePassXC 2.7.10 on Windows 11.

## wrong_privkey_encoding.kdbx

Contains one entry with attached PEM format OpenSSH private keys. The attached files are named `snakeoil_rsa.ENCODING` with ENCODING replaced by the encoding of the attached file. This file's purpose is to test that PEM encoded OpenSSH keys are being parsed as expected. Password is `password`. Hashing is AES-KDF with 1 round. Format is KDBXv4. Database made with KeePassXC 2.7.10 on Windows 11.

