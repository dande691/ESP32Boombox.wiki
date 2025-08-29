Error handling is handled by a custom `ErrorHandling` function.

It works similarly to `ESP_ERROR_CHECK`, but with few key differences:
- Printing details of the error only happens if debugging is enabled.
- Notifies the user that error has happened (by setting a global bool).
- Saves all important variables (like Audio configs, addresses etc) to EEPROM.

### Simplified working diagram:
![ErrorKaavio drawio](https://github.com/user-attachments/assets/36138484-449a-4039-bd2f-6b15d9f2fb88)
