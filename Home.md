Note: Each command need to append ASCII character(CR-"\r" and LF-"\n") in the end. But in the test app i made you don't need to append the ASCII character, it will be added automatically. 

* Write Command Format: Send-"AT+W_REG=AA;BBBB;CCCCCCCC\r\n", Response-"AT+W_REG:AA;BBBB;CCCCCCCC".

* Request Command Format: Send-"AT+R_REG=AA;BBBB\r\n", Response-"AT+W_REG:AA;BBBB;CCCCCCCC".

In the test app you will just send "AT+W_REG=AA;BBBB;CCCCCCCC" for write command and "AT+R_REG=AA;BBBB" for request command.
The CCCCCCCC is the value in hex format.
