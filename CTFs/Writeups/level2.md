## Running the binary

First thing i do is try to put random password to check program behaviour.

![alt text](image-1.png)

I can see "invalid license" window pop up.

## Dissasembling in IDA

Time to check for strings in IDA after pressing Shift + F12 I can see: 

![](image-2.png)

Right there we have program output asking for license and also both text from messagebox and titlebar.
Also right away we can see some interesting string : 'CTF{It'S_st!ll_eA$y?}'

Lets test this out. 

![alt text](image-3.png)


## Flag

'CTF{It'S_st!ll_eA$y?}'

