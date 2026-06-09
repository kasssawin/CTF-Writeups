## 1. Running the binary
Looks like basic program thats checking if flag is correct. After entering random flag as input, program ends and exit. We dont know much about program lets do some static analysis in disassembler.

## 2. Static Analysis
Lets take a look into disassembled program in IDA.  
First thing im doing is checking strings in IDA, if its not encypted i might find where flag validation logic is.  
![](screenshots/Level3.1.png)  
• We can see program output we ran into earlier while running binary.   
• We also see strings that looks like a feedback for correct/incorrect flag.   
• Theres also string that alert us that there is probably antidebug techique to stop us from dynamic analysis.  
• Strings tell us that program is using GCC compiler

String that interest me mostly is word "Correct!", becouse i assume thats where logic for my flag validation is. Lets check xREFs to that string then!

![alt text](screenshots/Level3.2.png)  

## 3. Dynamic Analysis
Now i will put breakpoint on **fgets** so i can track what this program is doing with input we give it.

Before doing any dynamic analysis i need to bypass debugger detection.  
Method i choosed is basic patching instruction from jz to jnz. 

![alt text](screenshots/Level3.3.png)

we can see that our input is stored in [rbp + buffer], and this address evaluation is stored in rax register and is moved to rcx.

there is also check if lenght of our imput is zero. I suppose it was a check if string is empty, however our input even when we just press enter is still one byte size.
> fgets function preserves the newline character, so pressing enter will still result in string lenght of one.

![alt text](screenshots/Level3.4.png)
This basic block calls subroutine "sub_7FF76F041430" which likely contains the password validation logic.RCX holds a pointer to user input. Return value is stored in EAX, and caller compares it against 1. This indicates the subroutine returns a boolean‑like success indicator.
> all function on windows x64 put their first int/pointer argument into RCX and return value in EAX register

![alt text](screenshots/Level3.5.png)
The function allocates a 0x30‑byte buffer on the stack and reconstructs a hidden string using 64‑bit immediates. It then compares the user input with this buffer using strcmp and returns 1 on match.
 
![alt text](screenshots/Level3.6.png)
After reconstructing the string at runtime using several 64‑bit immediate values, the complete buffer becomes visible on the stack. The subroutine then passes this buffer to strcmp, comparing it directly against the user input.

## 4. Flag

`CTF{YOu_UnderstAnd_h0W_thIs_wOrks,_riGht?}`

![alt text](screenshots/Level3.7.png)