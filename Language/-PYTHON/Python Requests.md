## Requests
- HTTP GET
```
r = requests.get(url)
```
- HTTP POST
```
r = requests.post(url, data=payload)
```
- HTTP PUT
```
r = requests.put(url, data=payload)
```
- HTTP DELETE
```
r = requests.delete(url)
```
## Output
- Status
```
r.status_code
```
- Raw
```
r.text
```
- JSON
```
r.json()
```
## Session
```
s = requests.Session()
```