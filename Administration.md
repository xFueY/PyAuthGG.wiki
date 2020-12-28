# Administration Documentation


## Setting it up
```python
import PyAuthGG

Admin = PyAuthGG.Administration("API KEY")
```

***

## FetchUser()

Arguments:
* Username

```python
Admin.FetchUser("xFueY")
```

Returns:
```json
{
   "status":"success",
   "username":"xFueY",
   "email":"xFueY@example.com",
   "rank":"0",
   "hwid":"XXXXXXXX-XXX-XXXX-XXXX-XXXXXXXXXXXXXX",
   "variable":"Developer",
   "lastlogin":"2020-12-28 08:09:27",
   "lastip":"1.1.1.1",
   "expiry":"2294-03-29 15:30:41"
}
```

***

## FetchUsedLicenses()

Arguments:
* Username

```python
Admin.FetchUsedLicenses("xFueY")
```

Returns:
```json
{
   "Licenses":[
      {
         "token":"XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
         "rank":"1",
         "used":"1",
         "used_by":"xFueY",
         "days":"1"
      },
      {
         "token":"XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
         "rank":"1",
         "used":"1",
         "used_by":"xFueY",
         "days":"1"
      }
   ]
}
```

***

## FetchUsers()

Arguments:
* No Arguments

```python
Admin.FetchUsers()
```

Returns:
```json
{
   "0":{
      "username":"xFueY",
      "email":"xFueY@example.com",
      "hwid":"XXXXXXXX-XXX-XXXX-XXXX-XXXXXXXXXXXXXX",
      "rank":"0",
      "variable":"Developer",
      "lastlogin":"2020-12-28 08:09:27",
      "lastip":"1.1.1.1",
      "expiry_date":"2294-03-29 15:30:41"
   }
}
```

***

## FetchUserCount()

Arguments:
* No Arguments

```python
Admin.FetchUserCount()
```

Returns:
```json
{
   "status":"success",
   "value":"1"
}
```

***

## DeleteUser()

Arguments:
* Username

```python
Admin.DeleteUser("xFueY")
```

Returns:
```json
{
   "status":"success",
   "info":"User has been deleted"
}
```

***

## ChangeVariable()

Arguments:
* Username
* Variable

```python
Admin.ChangeVariable("xFueY")
```

Returns:
```json
{
   "status":"success",
   "info":"User variable has been updated"
}
```

***

## ChangePassword()

Arguments:
* Username
* Password

```python
Admin.ChangePassword("xFueY", "MyNewPassword")
```

Returns:
```json
{
   "status":"success",
   "info":"Password has been updated"
}
```

***

## FetchLicense()

Arguments:
* License

```python
Admin.FetchLicense("XXXXX-XXXXX-XXXXX-XXXXX-XXXXX")
```

Returns:
```json
{
   "status":"success",
   "license":"XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
   "rank":"0",
   "used":"true",
   "used_by":"xFueY",
   "created":"2020-06-14 15:30:31"
}
```

***

## FetchLicenses()

Arguments:
* No Arguments

```python
Admin.FetchLicenses()
```

Returns:
```json
{
   "0":{
      "token":"XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
      "rank":"0",
      "used":"1",
      "used_by":"xFueY",
      "days":"99999"
   },
   "1":{
      "token":"XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
      "rank":"1",
      "used":"0",
      "used_by":"",
      "days":"1"
   },
   "2":{
      "token":"XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
      "rank":"1",
      "used":"0",
      "used_by":"",
      "days":"1"
   }
}
```

***

## FetchLicenseCount()

Arguments:
* No Arguments

```python
Admin.FetchLicenseCount()
```

Returns:
```json
{
   "status":"success",
   "value":"3"
}
```

***

## DeleteLicense()

Arguments:
* License

```python
Admin.DeleteLicense("XXXXX-XXXXX-XXXXX-XXXXX-XXXXX")
```

Returns:
```json
{
   "status":"success",
   "info":"License has been deleted"
}
```

***

## UnuseLicense()

Arguments:
* License

```python
Admin.UnuseLicense("XXXXX-XXXXX-XXXXX-XXXXX-XXXXX")
```

Returns:
```json
{
   "status":"success",
   "info":"License has been updated"
}
```

***

## GenerateLicense()

Arguments:
* Amount - Integer
* Days - Integer
* Level - Integer
* Format - Integer
* Prefix - String | Pass Empty String For Non Prefix Formats

Available Formats:<br>
![Formats](https://i.imgur.com/MY1lYZo.png)

```python
Admin.GenerateLicense(3, 9998, 1, 2, "")
```

Returns:
```json
{
   "0":"DZ19B-4C5K9-3ULLD-2UVCT-OEK26",
   "1":"MJMN7-B82ZJ-ORLYQ-80B54-SK763",
   "2":"AZPQ6-SCEQ7-WRIGE-P99RD-LBGGY"
}
```

***

## FetchHWID()

Arguments:
* Username

```python
Admin.FetchHWID("xFueY")
```

Returns:
```json
{
   "status":"success",
   "value":"XXXXXXXX-XXX-XXXX-XXXX-XXXXXXXXXXXXXX"
}
```

***

## ResetHWID()

Arguments:
* Username

```python
Admin.ResetHWID("xFueY")
```

Returns:
```json
{
   "status":"success",
   "info":"HWID has been succesfully reset"
}
```