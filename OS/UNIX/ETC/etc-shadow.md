- Holds user password hashes
```
[username]:[hash]:
[last_change]:  // Last password change date 
[min]:          // Minimum days required between changes
[max]:          // Maximum days password is valid
[warn]:         // Days before expiration warning
[inactive]:     // Number of days before account disabled 
[expire]:       // Account expiration date 
[reserved]:     // (Future use) 
```
- Hash types
	- 1 : MD5
	- 2 : Blowfish
	- 5 : SHA-256
	- 6 : SHA-512
	- y : yescrypt