# Welcome to the CS2610-Computer-Organization-Laboratory wiki!
## Assignment 1
Write the C and Assembly program to maintain a student database that has the following structure

    struct courses{
    int q1, q2, endsem, total;
    };

    struct student{
    struct courses c[5];

    };

    struct student s[50];

Also calculate the class average for each course. Assembly Implementation: Assume that the input data is stored from 0xb000 in the memory. Use both entry controlled and exit controlled loops in the program.

## Assignment 2
