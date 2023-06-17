**Formatting an SD card**

1. Use [fat32format](https://github.com/anzz1/DotUI-X/files/11605079/fat32format.zip)
2. Set options
    - Drive  
        *The drive letter of your SD card*
    - Allocation unit size 
        | Card capacity | Allocation unit size |
        |---|---|
        | <= 64 MB | 512 |
        | <= 128 MB | 1024 |
        | <= 256 MB | 2048 |
        | <= 8 GB | 4096 |
        | <= 16 GB | 8192 |
        | <= 32 GB | 16384 |
        | <= 64 TB | 32768 |
        | >= 64 TB | 65536 |
    - Volume label  
        `MiyooMini`
    - Quick Format:  
        :heavy_check_mark: *Yes* 
3. Press Start and wait for the process to finish.  
It can take a couple of minutes depending on the size and speed of the card and the reader.
