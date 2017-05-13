NAME                           INDEX (ZZ)         SUB INDEX(XXXX)           VALUE                                                     TYPE
FIRMWARE VERSION                  00                 0001            0000XXXX, first software version is "00001000"                      R

Input states                      00                 0100            BIT 0 = 1 if input 1 is active                                    R
                                                                        BIT 1 = 1 if input 2 is active                                    
                                                                        BIT 2 = 1 if input 3 is active    

Input idle state
(Define if positive               00                 0101            BIT 0 = 1 if idle state of input 1 is ADC input 1 > TRIGGER 1;    R/W
or negative triggering)                                                 BIT 0 = 0 if idle state of input 1 is ADC input 1 < TRIGGER 1;
                                                                        BIT 1 = 1 if idle state of input 2 is ADC input 2 > TRIGGER 2; 
                                                                        BIT 1 = 0 if idle state of input 2 is ADC input 2 < TRIGGER 2;
                                                                        BIT 2 = 1 if idle state of input 3 is ADC input 3 > TRIGGER 3; 
                                                                        BIT 2 = 0 if idle state of input 3 is ADC input 3 < TRIGGER 3;

Trigger input 1                      00                 0102            threshold to change state of the input from 0000000  to 0000FFFF  R/W
Trigger input 2                      00                 0103            threshold to change state of the input from 0000000  to 0000FFFF  R/W
Trigger input 3                      00                 0104            threshold to change state of the input from 0000000  to 0000FFFF  R/W

Hour meter 1                      00                 0105            Hour meter 1 in seconds from 00000000 to FFFFFFFF              R/W
Hour meter 2                      00                 0106            Hour meter 2 in seconds from 00000000 to FFFFFFFF              R/W
Hour meter 3                      00                 0107            Hour meter 3 in seconds from 00000000 to FFFFFFFF              R/W
ADC value 1                      00                 0108            Current value of ADC 1                                              R
ADC value 2                      00                 0109            Current value of ADC 2                                            R
ADC value 3                      00                 010A            Current value of ADC 3                                            R

Please note that the hour meter will count if :
    if the input idle state for this hour meter is 0 then :
        if the ADC1 value is greater than trigger input 1 : => counting up
    else if the input idle state for this hour meter is 1 then :
        if the ADC1 value is less than trigger input 1: => counting up