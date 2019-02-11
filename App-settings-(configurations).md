```json
{
  "Nx595e": {
    "Host": "http://111.222.333.444",
    "LoginName": "Abcd",
    "Password": "1234"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Kestrel": {
    "EndPoints": {
      "Http": {
        "Url": "http://*:595"
      }
    }
  }
}
```
Nx595e:Host: IP Address of the "NX-595E Secure Network" Web Interface
Nx595e:LoginName: A valid user name in the system (text)
Nx595e:Password: The password for the user access code (number)

Kestrel:EndPoints:Http:Url: IP address and port the Web API listen to (* for the default IP and 595 is the prefered port)