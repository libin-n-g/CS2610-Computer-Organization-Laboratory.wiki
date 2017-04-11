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

## Assignment 2 : Implementing Data/Code Descriptor in GDT/LDT

Modify Assignment -1 in such a way that it can store quiz1, quiz2 and End Sem marks in a read only segment. Store the total marks of each student and the class average of each course in a read/write memory segment. 


## Assignment 3 : ISR and exceptions 

Linux open source development team has requested you to develop a machine dependent low level authentication  mechanism(why?) to provide elevated access rights to some users. The elevated users have the additional benefit of gaining access to segments that are beyond their privilege levels (PLs). For example: Two users with PL1 will be given access to PL0 code/data, after authentication. Note that under normal circumstances, the two users with PL1 will be denied access to PL0 code and data.

In summary, we now have 3 different types of users in the system:
* Privileged user​ : who can rightfully access a segment
* Unprivileged user​ : who cannot access a segment
* Elevated User​ : who is not supposed to access, but is granted access to the segment after authentication, as mentioned above.

### Following are the specifications of the solution:

* The current user’s password is stored in a read only segment(A) starting at 0xb500
* The system allows two unprivileged users to have this elevated access. The password hashes of the elevated users are stored in a read only segment(B) starting at 0xb600
* Password Hash is calculated by incrementing the user’s password by 0x230.
* When the elevated user tries to perform Mov [ES:0x20], 0xcafe , an interrupt is triggered, since the system does not know if he is an unprivileged user or an elevated user.
* The ISR retrieves the current user’s password(from A), calculates the hash and checks against the list of elevated user password hashes(from B) one by one.
* If the check succeeds, then the user is an elevated user and needs to be granted access. Therefore, the privilege level of the segment ES is changed to the required privilege level (of 1), so that the elevated user can now access the segment.
* If the check does not succeed, then terminate the system by issuing an “int 3” interrupt, after indicating that something bad has happened.
### Memory Layout:

+ a000 - afff : Code Segment
+ b500 - b5ff : Current User Password (A)
+ b600 - b6ff : Elevated User's Password repository (B)
+ b700 - b7ff : PL0 segment which the user tries to access (ES in the example)

## Assignment 4 : Paging and Virtual Memory 
Use the following Video Links to Learn about Paging and virtual Memory:

<https://www.youtube.com/watch?v=tdQMmG0gcPo&t=3s>

<https://www.youtube.com/watch?v=s9nLiUiFakc>

## Assignment 5 : Task Switching 

+ Task switching using call gate and Task gate 