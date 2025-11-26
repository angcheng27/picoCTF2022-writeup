I knew that I would need to run the python script on the encrypted flag file, so I did
```
python3 patchme.flag.py flag.txt.enc
```

However, the program asked for a password. I didn't know what the password is so I decided to take a look at the python code.
When loking at the code, I notice:
```
def level_1_pw_check():
    user_pw = input("Please enter correct password for flag: ")
    if( user_pw == "ak98" + \
                   "-=90" + \
                   "adfjhgj321" + \
                   "sleuth9000"):
        print("Welcome back... your flag, user:")
        decryption = str_xor(flag_enc.decode(), "utilitarian")
        print(decryption)
        return
    print("That password is incorrect")
```
Something that struck my eye was user_pw, so I concatenated the string to get the password: ak98-=90adfjhgj321sleuth9000

Submitting that password resulted in the flag being decrypted, which was: picoCTF{p47ch1ng_l1f3_h4ck_e40c120e}