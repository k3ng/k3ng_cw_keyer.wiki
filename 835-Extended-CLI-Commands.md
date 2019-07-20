
            eepromdump              - do a byte dump of EEPROM for troubleshooting
            saveeeprom <filename>   - store EEPROM in a file
            loadeeprom <filename>   - load into EEPROM from a file
            printlog                - print the SD card log
            clearlog                - clear the SD card log
            ls <directory>          - list files in SD card directory
            cat <filename>          - print filename on SD card
            pl <transmitter> <mS>   - Set PTT lead time
            pt <transmitter> <mS>   - Set PTT tail time
            pa <transmitter> <mS>   - Set the Active time for the sequencer
            pi <transmitter> <mS>   - Set the Inactive time for the sequencer

    eepromdump: lists in the terminal window a dump of the contents of EEPROM. This is useful for troubleshooting
    timing: lists in the terminal window the lead and tail times on the PTT lines for each of the six possible transmitter outputs

The commands that interact on the SD card are-
    SAVEEEPROM: saves the contents of EEPROM to a file on the SD card
    LOADEEPROM: loads the contents of a file on the SD card to EEPROM
    PRINTLOG:   prints the contents of the file keyer.log that is on the SD card
    CLEARLOG:   clears the contents of the file keyer.log that is on the SD card
    LS:         list the files that are on the SD card
    CAT:        print a file that is on the SD card    


