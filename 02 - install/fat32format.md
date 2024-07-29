**Formatting an SD card (Windows)**

1. Use [fat32format](https://github.com/anzz1/DotUI-X/files/11605079/fat32format.zip)
2. Set options
    - Drive  
        *The drive letter of your SD card*
    - Allocation unit size 
        | Card capacity | Allocation unit size |
        |---|---|
        | < 128 GB | 512 |
        | < 256 GB | 1024 |
        | < 512 GB | 2048 |
        | < 1 TB | 4096 |
        | < 2 TB | 8192 |
        | < 4 TB | 16384 |
        | < 8 TB | 32768 |
        | <= 16 TB | 65536 |
    - Volume label  
        `MiyooMini`
    - Quick Format:  
        :heavy_check_mark: *Yes* 
3. Press Start and wait for the process to finish.  
It can take a couple of minutes depending on the size and speed of the card and the reader.
