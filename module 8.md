# EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER

## Aim:
To write a C program print the lowercase English word corresponding to the number

## Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"
4.	Exit the program.
 
## Program:
```
#include<stdio.h>
int main()
{
    int n;
    scanf("%d",&n);
    switch(n)
    {
        case 71:
        printf("seventy one\n");
        break;
        case 72:
        printf("seventy two\n");
        break;
        case 73:
        printf("seventy three");
        break;
        case 74:
        printf("seventy four");
        break;
        case 75:
        printf("seventy five");
        break;
        case 76:
        printf("seventy six");
        break;
        case 77:
        printf("seventy seven");
        break;
        case 78:
        printf("seventy eight");
        break;
        case 79:
        printf("seventy nine");
        break;
        default:
        printf("Greater than 79");
        break;
    }
    return 0;
}
```

## Output:

<img width="617" height="305" alt="437941151-ad76db39-2383-49b7-8d9a-4c58227ac15c" src="https://github.com/user-attachments/assets/c92b9092-42a7-481e-a008-b4f9853e5402" />
