# Lab 8 Forensic

Link bài: https://github.com/vonderchild/digital-forensics-lab/tree/main/Lab%2008

### 1. It may have been copied to the clipboard.

```bash
python2 vol.py -f  /home/shirou/Downloads/memdump_challenge.mem --profile Win7SP1x64 clipboard
Volatility Foundation Volatility Framework 2.6.1                                                                                           
Session    WindowStation Format                         Handle Object             Data                                                     
---------- ------------- ------------------ ------------------ ------------------ --------------------------------------------------                        
         1 WinSta0       CF_UNICODETEXT               0x18027b 0xfffff900c1e6d260 flag{s0m3_stuff_c0p13d_1n_th3_cl1pb0ard}                                  
         1 WinSta0       CF_TEXT                          0x10 ------------------                                                                           
         1 WinSta0       0xa0103L               0x200000000000 ------------------                                                                           
         1 WinSta0       CF_TEXT                           0x1 ------------------                                                                           
         1 ------------- ------------------            0xa0103 0xfffff900c210e780
```

### 2. It may have been searched for on the internet.

```bash
python2 vol.py -f  /home/shirou/Downloads/memdump_challenge.mem --profile Win7SP1x64 iehistory
...
**************************************************
Process: 1164 iexplore.exe
Cache type "URL " at 0xd36000
Record length: 0x100
Location: Visited: w@http://example.com/?flag=flag{1nt3rn3t_3xpl0r3r_h1st0ry_1n_m3m0ry_dump}
Last modified: 2023-04-02 14:22:36 UTC+0000
Last accessed: 2023-04-02 14:22:36 UTC+0000
File Offset: 0x100, Data Offset: 0x0, Data Length: 0xbc
**************************************************
...
```

### 3. It may have been saved in an environment variable.

```bash
python2 vol.py -f  /home/shirou/Downloads/memdump_challenge.mem --profile Win7SP1x64 envars | grep 'flag{'
Volatility Foundation Volatility Framework 2.6.1
    1996 taskhost.exe         0x00000000001f1320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    1080 dwm.exe              0x00000000001b1320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    1448 explorer.exe         0x0000000007113c50 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    1820 VBoxTray.exe         0x0000000000281320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    2124 notepad.exe          0x0000000000261320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    2768 mspaint.exe          0x0000000000251320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    2888 iexplore.exe         0x0000000000091320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    1164 iexplore.exe         0x0000000000321320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    2196 cmd.exe              0x00000000003c61c0 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
     976 notepad.exe          0x00000000002e1320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
    2804 DumpIt.exe           0x00000000003f1320 flag                           flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
```

### 4. It may have been executed as a command.

```bash
python2 vol.py -f  /home/shirou/Downloads/memdump_challenge.mem --profile Win7SP1x64 cmdscan
Volatility Foundation Volatility Framework 2.6.1
**************************************************
CommandProcess: conhost.exe Pid: 1520
CommandHistory: 0x388bd0 Application: cmd.exe Flags: Allocated, Reset
CommandCount: 1 LastAdded: 0 LastDisplayed: 0
FirstCommand: 0 CommandCountMax: 50
ProcessHandle: 0x64
Cmd #0 @ 0x38cf70: echo ZmxhZ3tnMDBkXzBsZF9jMG5zMGwzX2gxc3Qwcnl9 > flag.txt && notepad.exe flag.txt
Cmd #15 @ 0x320158: 8
Cmd #16 @ 0x387d30: 8
**************************************************
CommandProcess: conhost.exe Pid: 2680
CommandHistory: 0x308be0 Application: DumpIt.exe Flags: Allocated
CommandCount: 0 LastAdded: -1 LastDisplayed: -1
FirstCommand: 0 CommandCountMax: 50
ProcessHandle: 0x64
Cmd #15 @ 0x2a0158: 0
Cmd #16 @ 0x307d50: 0
```

**flag{g00d_0ld_c0ns0l3_h1st0ry}**

### 5. It may have been drawn using MSPaint.

```bash
┌──(shirou㉿kali)-[~/Downloads/volatility]
└─$ python2 vol.py -f  /home/shirou/Downloads/memdump_challenge.mem --profile Win7SP1x64 memdump -p 2768 --dump-dir /home/shirou/Downloads/mem1 
Volatility Foundation Volatility Framework 2.6.1
************************************************************************
Writing mspaint.exe [  2768] to 2768.dmp

┌──(shirou㉿kali)-[~/Downloads/volatility]
└─$ cd ../mem1/

┌──(shirou㉿kali)-[~/Downloads/mem1]
└─$ strings -el 2768.dmp | grep 'flag{'
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
=flag{3
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag{h1dd3n_1n_th3_n01s3}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
http://example.com/?flag=flag{1nt3rn3t_3xpl0r3r_h1st0ry_1n_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag=flag{3nv1r0nm3nt_v4r14bl3_c4n_4ls0_b3_3xtr4ct3d_fr0m_m3m0ry_dump}
flag{s0m3_stuff_c0p13d_1n_th3_cl1pb0ard}
http://example.com/?flag=flag{1nt3rn3t_3xpl0r3r_h1st0ry_^
http://example.com/?flag=flag{1nt3rn3t_3xpl0r3r_h1st0ry_1n_m3m0ry_dump}
```
**flag{h1dd3n_1n_th3_n01s3}**
