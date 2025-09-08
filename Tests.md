# /tests KeePass Databases

The databases in the /tests subdirectory were made for use in automated tests. The standard password for all of them is `password`. The password hashing settings have been chosen to be deliberately weak, to speed up testing. Those settings shouldn't be used for your actual database. The specific purposes and other information about each database are documented as follows.

# test0.kdbx

A bare minimum version 4 database, with no entries. password is `password`. Hashing is AES-KDF with 1 round. Format is KDBXv4. Database made with KeePass 2.59. Its purpose is to test the bare minimum functionality of database reading and decrypting.

