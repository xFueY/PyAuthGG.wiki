# Application Documentation

## Setting it up
```python
import PyAuthGG

App = PyAuthGG.Application("API KEY", "AID", "SECRET_KEY")
```

***

## Info()

Arguments:
* No Arguments

```python
App.Info()
```

Returns:
```json
{
   "status":"Enabled",
   "developermode":"Disabled",
   "hash":"8967488e25e7b7c4c4ef056d7ba4f177",
   "version":"1.6.1",
   "downloadlink":"https://example.com/downloads/Application.exe",
   "freemode":"Disabled",
   "login":"Enabled",
   "register":"Enabled",
   "users":"1",
   "name":"xFueYs Application"
}
```

***