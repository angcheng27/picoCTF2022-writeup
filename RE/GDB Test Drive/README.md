After installing the file, I made it an executable:
```
$ chmod +x gdbme
```

However, I didn't have gdb installed on my Kali VM so I had to run:
```
$ sudo apt-get install gdb
```

Afterwards, I was able to run 
```
$ gdb gdbme
```
which started gdb. 

To see the code and parse through it, I ran
```
(gdb) layout asm
```
From there I looked at the code and noticed that if I run through *(main+99), the program will sleep for an infinite time.
Therefore, I did
```
(gdb) break *(main+99)
(gdb) run
(gdb) jump *(main+104)
```
This ensures that I run up to the break at *(main+99), skip over it, and run everything after.

This gave me the flag: picoCTF{d3bugg3r_dr1v3_7e8f2155}
