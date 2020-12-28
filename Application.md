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

## Login()

Arguments:
* Username
* Password

```python
App.Login("xFueY", "MyPassword")
```

Returns:
```json
{
   "result":"success",
   "id":"12345",
   "username":"xFueY",
   "hwid":"XXXXXXXX-XXX-XXXX-XXXX-XXXXXXXXXXXXXX",
   "email":"xFueY",
   "uservar":"testing",
   "rank":"0",
   "ip":"1.1.1.1",
   "expiry":"2294-03-29 15:30:41",
   "variables":{
      
   }
}
```

***

## Register()

Arguments:
* License
* Username
* Email
* Password

```python
App.Register("XXXXX-XXXXX-XXXXX-XXXXX-XXXXX", "xFueY", "xFueY@example.com", "MyPassword")
```

Returns:
```json
{
   "result":"success"
}
```

***

## Extend()

Arguments:
* License
* Username
* Password

```python
App.Extend("XXXXX-XXXXX-XXXXX-XXXXX-XXXXX", "xFueY", "MyPassword")
```

Returns:
```json
{
   "result":"success"
}
```

***

## ForgotPassword()

Arguments:
* Username

```python
App.ForgotPassword("xFueY")
```

Returns:
Success
```json

```
Failed
```json
{
   "result":"failed",
   "info":"Try again in 15 minutes"
}
```

***

## ChangePassword()

Arguments:
* Username
* Password
* NewPassword

```python
App.ChangePassword("xFueY", "MyPassword", "MyNewPassword")
```

Returns:
Success
```json
{
   "result":"success"
}
```
Invalid Details
```json
{
   "result":"invalid_details"
}
```
***

## Log()

Arguments:
* Username
* Action

```python
App.Log("xFueY", "Logged In")
```

Returns:
```json
{
   "result":"success"
}
```

***