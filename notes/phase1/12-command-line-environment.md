# Session 12  Command-line Environment


Date 18-12-2026  Time: ~6h

## 5 Facts:
1. Shell Programs receive arguments when executed.
2. When using the operator '|', the programs operate in parallel flowing from one program to the next.
3. To assign variables in the shell, we use the following syntax: variable=command. Environment Variables (PATH, HOME, etc..)are conventionally written in capital letters, though again it is a convention, not a requirement.
4. By default, a shell script returns exit code zero in the case of a successful run. Normally, zero means everything went well while nonzero values indicate issues. 
5. Signals are a communication mechanism that interrupts running programs, has the process deal with the signal, then resumes execution but probably changing stuff depending on what the signal asks of the program. Also, some signals stop the process without returning to execute.

## Confused by:
1. How 'grep' works, got that after trying a few simple examples.
2. Setting up a remote machine wasn't easy, but I found out I can just set one up locally on my virtual machine.

## Next:
 Session 13: LAB: Bandit levels 0-9.