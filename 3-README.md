
This project is for CSE233 (Operating Systems) – Assignment 2. In this assignment, I worked with some basic C programs on Linux. I learned how to create a new process using `fork()`, work with multiple C files, connect them together, and use a Makefile to build and run the programs.

process_creation.c: This file shows how to create a child process using `fork()`. It also prints the process ID of both the parent and child using `getpid()`.

file1.c & file2.c: These two files show how to work with more than one C file. The first file contains the `hello()` function, and the second file calls this function from `main()`. Both files are compiled together to create one program called `output_program`.

simple_program.c: This is a simple C program that I used with the `ldd` command to check which shared libraries are needed by the program.

answers.txt: This file contains my answers about the Lab 5 examples. It also explains the difference between the linker, which connects different code files together, and the loader, which loads the program into memory so it can run.

Makefile: I used this file to make building and running the programs easier. Instead of writing long commands every time, I can use `make all`, `make run`, and `make clean`.
LICENSE: This file contains the MIT License, which allows other people to use and modify the project under its conditions.
