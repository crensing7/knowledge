- Foundation of data communication on the web
- Request-response protocol used by web browsers and server to exchange information, such as loading webpages, downloading files, and submitting forms
- Features
	- Stateless
		- Each request is independent, the server does not retain client session information
	- [[Client]]/[[Glossary/Server]] Model
	- Uses [[TCP (Transport Control Protocol)|TCP]]
	- [[TCP-UDP Ports|Port 80]] Unsecured
	- [[TCP-UDP Ports|Port 443]] Secure with [[SSL (Secure Sockets Layer)|SSL]]/[[TLS (Transport Layer Security)|TLS]]
- Methods
	- POST ^e66124
		- Send information
	- GET
		- Retrieve information
	- PUT
		- Updates existing data
	- DELETE
		- Removes resource from the server
	- HEAD
		- Retrieves only headers to check resource status
	- OPTIONS
		- Returns supported methods for resource
	- PATCH
		- Partially updates resource
- [[HTTP Codes]]
- Message Structure
	- Start Line
		- Method
		- URL
		- Version
	- Headers
	- *Blank Line
	- Body
## Request-Line
```
Method Request-URI HTTP-Version[CRLF]
```
- Method
	- GET
	- HEAD
		- only pulls headers, not body
	- POST
- HTTP-Version
	- HTTP/\[version]
## Response-Line
```
HTTP-Version Status-Code Reason-Phrase
```
- Status-Code
	- 1xx : Informational (unused, reserved for later)
	- 2xx : Success
	- 3xx : Redirection
	- 4xx : Client Error
	- 5xx : Server Error
- Reason-Phrase
## Data
- URL Parameters
	- ?key=value&key2=value2
- Form Data
	- x-www-form-urlencoded
		- % encoding for non alphanum characters
		- key=value
	- multipart/form-data
		- values are sent in blocks
		- user agent-defined delimiter
			- boundary="delimiter12345"
		- Content-Disposition: form-data; name="key"
			- describes keys
	- text/plain
		- yep