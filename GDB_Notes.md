#include <iostream>
#include <bits/stdc++.h>

using namespace std;

int fib(int n)
{
	if (n <= 1)
		return n;
	return fib(n - 1) + fib(n - 2);
}

int main(int argc, char** argv)
{
	if (argc > 1)
	{
		cout << "arg:" << argv[1] << endl;
	}
	int n = 9;
	cout << fib(n) << endl;
	getchar();
	return 0;
}

Calling with args :

gdb fib  --args xyz
set args xyz
r xyz

Stop:
	kill
Break:
	SET:
break main 
break fib.cpp:16
break fib / break 'BST::add(<TAB>
b 17 if $_streq(argv[1], "wg")
//cond 4 ((int)strcmp(argv[1], "wg")) == 0
info break
$_memeq(buf1, buf2, length)
$_regex(str, regex)
$_streq(str1, str2)
$_strlen(str)

watch [-l|-location] expr [thread thread-id] [mask maskvalue]
watch: gdb will break when a write occurs
rwatch: gdb will break wnen a read occurs
awatch: gdb will break in both cases



	DELETE:

delete 1
delete // will delete all break points 

List:

list [14] 

Viewing Variables, Registers and Memory:

		
PRINT or DUMP INFORMATION :
print
display / undisplay
info frame
info stack / bt / where
info registers
info functions 


STEPPING:

step
next
continue
finish
Continue running until just after function in the selected stack frame returns
stepi Execute one machine instruction, then stop and return to the debugger.
nexti Execute one machine instruction, but if it is a function call, proceed until the function returns.

	kill
	
	The set step-mode on command causes the step command to stop at the first instruction of a function which contains no debug line information rather than stepping over it.

		until   

STACK:
	info stack / bt / where
	frame n
 	up
down
frame apply all p j



Convenience Variables:
	
show convenience


e.g set variable n = 5

THREAD: 
	info thread
	thread apply all where/bt
	thread [id]




pstack $pid

