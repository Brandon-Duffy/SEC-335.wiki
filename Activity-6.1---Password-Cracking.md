* Grab Password Hashes

/etc/shadow file stores password hashes for user accounts. Can use 'cat' to grab hashes and output them to a file. 

To grab accounts that only have a hash, `sudo awk -F: 'length($2) > 1 {print $0}' /etc/shadow`

* Format of shadow file

The shadow file follows this format: `username:$id$salt$hashedpassword:lastchange:min:max:warn:inactive:expire`

Username = account name

$id = Hashing algorithm used. 
* $1$ - MD5
* $2a$ - Blowfish
* $5% - SHA256
* $6$ - SHA512

$salt = random string used to randomize hashes

$hashedpassword = Hash after applying the hashing algorithm and salt.

* Unshadow

Unshadow merges both /etc/passwd and /etc/shadow for cracking. 
`sudo unshadow /etc/passwd /etc/shadow > unshadowed.txt`

With this format, JtR and Hashcat can be used with the file. 

* Cracking with JtR

Like in the lab, the format for JtR looks like:

`john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt`

* Hashcat

![image](https://github.com/user-attachments/assets/0accc58b-6fcf-4b53-962e-89f4a41b4778)

Use both unshadowed file and password file. 


* Hashing Resource:

[Hashcat.net](https://hashcat.net/wiki/doku.php?id=example_hashes)