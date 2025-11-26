Since this is a Java program, I first needed to compile the program before I am able to execute it.
```
javac SafeOpener.java
```

After seeing it create the .class file, I was able to execute the program.
```
java SafeOpener
```

After running the program, it asked to enter the password for the safe. I looked into the .java code and noticed in the last method:
```
String encodedkey = "cGwzYXMzX2wzdF9tM18xbnQwX3RoM19zYWYz";
```
However, I wondered how it was encoded, something I would need to be able to decode it. Within the declarations near the top of the code, I see
```
Base64.Encoder encoder = Base64.getEncoder();
```
which meant that the string was encoded with Base64. 

I threw the string into any Base64 decoder and got the password. Double checked with the program and got the result: Sesame Open, which meant that my password was correct.

Therefore, the flag for this challenge was: picoCTF{pl3as3_l3t_m3_1nt0_th3_saf3}.
(this is where I forgot to add the CTF part of the flag and took me a minute to realize why my flag wasn't being accepted lmao)