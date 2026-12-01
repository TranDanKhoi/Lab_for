# Lab 6 Forensic

Link bài: https://github.com/vonderchild/digital-forensics-lab/tree/main/Lab%2006#analyzing-a-disk-image

## Utilize the disk image from the section Analyzing a Disk Image to answer the following questions:

### 1. What are the MD5 and SHA1 hashes of the `note.txt` file?

![](hash.png)

### 2. What's the MFT record number of the `note.txt` file? The answer may vary depending on the method used.

![](record_number.png)

### 3. Can you determine the parent directory of the file named `$Txf`? You can use either analyzeMFT or MFTECmd to inspect the contents of the `$MFT` file to answer this question.

![](MFTECmd.png)
![](parent.png)

### 4. The `meme.jpeg` image was originally downloaded from a twitter URL. Can you use MFTECmd to determine the original URL?

![](url.png)

### 5. Can you analyze the `$Boot` file and determine the volume serial number in raw hexadecimal format?

![](volume_serial.png)
