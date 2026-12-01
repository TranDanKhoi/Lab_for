# Lab 10 Forensic

Link bài: https://github.com/vonderchild/digital-forensics-lab/tree/main/Lab%2010

### 1. 48bb6e862e54f2a795ffc4e541caed4d

```bash
hash-identifier 48bb6e862e54f2a795ffc4e541caed4d
   #########################################################################       
   #     __  __                     __           ______    _____           #       
   #    /\ \/\ \                   /\ \         /\__  _\  /\  _ `\         #       
   #    \ \ \_\ \     __      ____ \ \ \___     \/_/\ \/  \ \ \/\ \        #                    
   #     \ \  _  \  /'__`\   / ,__\ \ \  _ `\      \ \ \   \ \ \ \ \       #                    
   #      \ \ \ \ \/\ \_\ \_/\__, `\ \ \ \ \ \      \_\ \__ \ \ \_\ \      #                    
   #       \ \_\ \_\ \___ \_\/\____/  \ \_\ \_\     /\_____\ \ \____/      #                            
   #        \/_/\/_/\/__/\/_/\/___/    \/_/\/_/     \/_____/  \/___/  v1.2 #                            
   #                                                             By Zion3R #                                                 
   #                                                    www.Blackploit.com #                                                 
   #                                                   Root@Blackploit.com #                                                 
   #########################################################################                                                 
--------------------------------------------------                                                                           

Possible Hashs:
[+] MD5
[+] Domain Cached Credentials - MD4(MD4(($pass)).(strtolower($username)))

john --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt --format=RAW-MD5
Using default input encoding: UTF-8                                                                                                        
Loaded 1 password hash (Raw-MD5 [MD5 256/256 AVX2 8x3])                                                                                    
Warning: no OpenMP support for this hash type, consider --fork=4
Note: Passwords longer than 18 [worst case UTF-8] to 55 [ASCII] rejected
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
easy             (?)     
1g 0:00:00:00 DONE (2026-11-30 10:38) 20.00g/s 3448Kp/s 3448Kc/s 3448KC/s florida69..eagames
Use the "--show --format=Raw-MD5" options to display all of the cracked passwords reliably
Session completed
```

### 2. 0458ce29e1b0edb36665db68dc96f976dbce98a54696376d7297fce33e56de171d2d7f1ceaa9cbc74dd948c6d13a80dc0d2239ab5abe5f74e4506c9683f13fa7

```bash
hash-identifier 0458ce29e1b0edb36665db68dc96f976dbce98a54696376d7297fce33e56de171d2d7f1ceaa9cbc74dd948c6d13a80dc0d2239ab5abe5f74e4506c9683f13fa7
   #########################################################################
   #     __  __                     __           ______    _____           #
   #    /\ \/\ \                   /\ \         /\__  _\  /\  _ `\         #
   #    \ \ \_\ \     __      ____ \ \ \___     \/_/\ \/  \ \ \/\ \        #
   #     \ \  _  \  /'__`\   / ,__\ \ \  _ `\      \ \ \   \ \ \ \ \       #
   #      \ \ \ \ \/\ \_\ \_/\__, `\ \ \ \ \ \      \_\ \__ \ \ \_\ \      #
   #       \ \_\ \_\ \___ \_\/\____/  \ \_\ \_\     /\_____\ \ \____/      #
   #        \/_/\/_/\/__/\/_/\/___/    \/_/\/_/     \/_____/  \/___/  v1.2 #
   #                                                             By Zion3R #
   #                                                    www.Blackploit.com #
   #                                                   Root@Blackploit.com #
   #########################################################################
--------------------------------------------------

Possible Hashs:
[+] SHA-512
[+] Whirlpool

john --wordlist=/usr/share/wordlists/rockyou.txt hash2.txt --format=Raw-SHA512                                                         
Using default input encoding: UTF-8
Loaded 1 password hash (Raw-SHA512 [SHA512 256/256 AVX2 4x])
Warning: poor OpenMP scalability for this hash type, consider --fork=4
Will run 4 OpenMP threads
Note: Passwords longer than 37 [worst case UTF-8] to 111 [ASCII] rejected
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
michael1997      (?)     
1g 0:00:00:00 DONE (2026-11-30 10:50) 16.67g/s 14336Kp/s 14336Kc/s 14336KC/s milfie..melanie42
Use the "--show" option to display all of the cracked passwords reliably
Session completed
```

### 3. 11adeb3106116457ba233b1ef0989ff6b15f590cfe1ab0a7ce00401c429bd58c Hint: The password is made up of 5 characters with the first character being an uppercase alphabet, followed by two digits, then a lowercase alphabet, and finally a symbol.

```bash
hash-identifier 11adeb3106116457ba233b1ef0989ff6b15f590cfe1ab0a7ce00401c429bd58c
   #########################################################################
   #     __  __                     __           ______    _____           #
   #    /\ \/\ \                   /\ \         /\__  _\  /\  _ `\         #
   #    \ \ \_\ \     __      ____ \ \ \___     \/_/\ \/  \ \ \/\ \        #
   #     \ \  _  \  /'__`\   / ,__\ \ \  _ `\      \ \ \   \ \ \ \ \       #
   #      \ \ \ \ \/\ \_\ \_/\__, `\ \ \ \ \ \      \_\ \__ \ \ \_\ \      #
   #       \ \_\ \_\ \___ \_\/\____/  \ \_\ \_\     /\_____\ \ \____/      #
   #        \/_/\/_/\/__/\/_/\/___/    \/_/\/_/     \/_____/  \/___/  v1.2 #
   #                                                             By Zion3R #
   #                                                    www.Blackploit.com #
   #                                                   Root@Blackploit.com #
   #########################################################################
--------------------------------------------------

Possible Hashs:
[+] SHA-256
[+] Haval-256

hashcat -m 1400 -a 3 11adeb3106116457ba233b1ef0989ff6b15f590cfe1ab0a7ce00401c429bd58c ?u?d?d?l?s
hashcat (v7.1.2) starting
Watchdog: Temperature abort trigger set to 90c

Host memory allocated for this attack: 513 MB (2236 MB free)

11adeb3106116457ba233b1ef0989ff6b15f590cfe1ab0a7ce00401c429bd58c:N00b_
                                                          
Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 1400 (SHA2-256)
Hash.Target......: 11adeb3106116457ba233b1ef0989ff6b15f590cfe1ab0a7ce0...9bd58c
Time.Started.....: Mon Nov 30 11:22:07 2026 (0 secs)
Time.Estimated...: Mon Nov 30 11:22:07 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Mask.......: ?u?d?d?l?s [5]
Guess.Queue......: 1/1 (100.00%)
Speed.#01........:  1288.9 kH/s (0.98ms) @ Accel:1024 Loops:16 Thr:1 Vec:8
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 65536/2230800 (2.94%)
Rejected.........: 0/65536 (0.00%)
Restore.Point....: 0/85800 (0.00%)
Restore.Sub.#01..: Salt:0 Amplifier:0-16 Iteration:0-16
Candidate.Engine.: Device Generator
Candidates.#01...: M23a_ -> F57g-
Hardware.Mon.#01.: Util: 26%

Started: Mon Nov 30 11:21:49 2026
Stopped: Mon Nov 30 11:22:08 2026
```

### 4. $6$sup3rstr0ngs4lt$fZt5XYt.hdLFCs7YOlSIXT.0cDaNIhtP5QdDRdYP6OD349oD8hR9mEYueBRxaSAEHtAJ85wYYNyEELJkb0QSW1 Hint: Google "salt" in the context of hashing.

salt: **sup3rstr0ngs4lt**

Khi để hash như trên thì ta biết được salt rồi việc còn lại sài tool thôi và password nằm trong wordlist

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt hash4.txt
Using default input encoding: UTF-8
Loaded 1 password hash (sha512crypt, crypt(3) $6$ [SHA512 256/256 AVX2 4x])
Cost 1 (iteration count) is 5000 for all loaded hashes
Will run 4 OpenMP threads
Note: Passwords longer than 26 [worst case UTF-8] to 79 [ASCII] rejected
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
batman1234       (?)     
1g 0:00:00:24 DONE (2026-12-01 11:44) 0.04005g/s 9985p/s 9985c/s 9985C/s beetle2..awesome8
Use the "--show" option to display all of the cracked passwords reliably
Session completed
```

### 5. 7484c9a3d50e649f50411c58317eb7c6c6e506a94b04ebb87dd8715ce16de0d8e41a4894f9be4bbc7dbc204e1f7103e7b75844f78ce288f89befdfb53f9f5ac8 Hint: The password belongs to someone who has a dog named Scooby and likes to use underscores to separate words. Additionally, the password starts with a capital letter, and the rest of the characters are lowercase. It may be helpful to consult the rockyou.txt wordlist and apply some rules using either John or Hashcat.

```bash
hash-identifier 7484c9a3d50e649f50411c58317eb7c6c6e506a94b04ebb87dd8715ce16de0d8e41a4894f9be4bbc7dbc204e1f7103e7b75844f78ce288f89befdfb53f9f5ac8
   #########################################################################
   #     __  __                     __           ______    _____           #
   #    /\ \/\ \                   /\ \         /\__  _\  /\  _ `\         #
   #    \ \ \_\ \     __      ____ \ \ \___     \/_/\ \/  \ \ \/\ \        #
   #     \ \  _  \  /'__`\   / ,__\ \ \  _ `\      \ \ \   \ \ \ \ \       #
   #      \ \ \ \ \/\ \_\ \_/\__, `\ \ \ \ \ \      \_\ \__ \ \ \_\ \      #
   #       \ \_\ \_\ \___ \_\/\____/  \ \_\ \_\     /\_____\ \ \____/      #
   #        \/_/\/_/\/__/\/_/\/___/    \/_/\/_/     \/_____/  \/___/  v1.2 #
   #                                                             By Zion3R #
   #                                                    www.Blackploit.com #
   #                                                   Root@Blackploit.com #
   #########################################################################
--------------------------------------------------

Possible Hashs:
[+] SHA-512
[+] Whirlpool

awk '{print toupper(substr($0,1,1)) substr($0,2) "_scooby"}' /usr/share/wordlists/rockyou.txt > Rockyou.txt

john --format=raw-sha512 --wordlist=Rockyou.txt hash5.txt
Using default input encoding: UTF-8
Loaded 1 password hash (Raw-SHA512 [SHA512 256/256 AVX2 4x])
Warning: poor OpenMP scalability for this hash type, consider --fork=4
Will run 4 OpenMP threads
Note: Passwords longer than 37 [worst case UTF-8] to 111 [ASCII] rejected
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
Michael1997_scooby (?)     
1g 0:00:00:00 DONE (2026-12-01 12:58) 9.091g/s 7819Kp/s 7819Kc/s 7819KC/s Milfie_scooby..Melanie42_scooby
Use the "--show" option to display all of the cracked passwords reliably
Session completed
```