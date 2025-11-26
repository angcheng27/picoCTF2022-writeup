Same idea as file-run1...

## Creating executable
```
$ chmod +x run
```

However, running the program with just
```
$ ./run.v2
```
resulted in the error: Run this file with only one argument.

So instead I did this:
```
$ ./run.v2 5
```
which resulted in this: Won't you say 'Hello!' to me first?

So I knew the argument I needed to input was "Hello!"

## Running the program
```
$ ./run.v2 Hello!
```

Which gave me the flag: picoCTF{F1r57_4rgum3n7_c2db2786}