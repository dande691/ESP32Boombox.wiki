Error handling is handled by a custom ErrorHandling, its almost identical to ESP_ERROR_CHECK but instead of printing the information and aborting, it only prints if we are debuggind and tells the end-user we had an error, then it saves every variable to EEPROM and aborts.

### Simplified working drawing:
![ErrorKaavio drawio](https://github.com/user-attachments/assets/36138484-449a-4039-bd2f-6b15d9f2fb88)
