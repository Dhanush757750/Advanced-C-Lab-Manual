# EXP NO:1 C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.

## Aim:
To write a C program for array of structure to check eligibility for the vaccine person age above 6 years of age.

## Algorithm:
1.	Declare structure eligible with age (integer) and n (character array)
2.	Declare variable e of type eligible
3.	Input age and name using scanf, store in e
4.	If e.age <= 6
-	Print "Vaccine Eligibility: No"
Else
-	Print "Vaccine Eligibility: Yes"
5.	Print details (e.age, e.n)
6.	Return 0


## Program:

```
#include<stdio.h>
#include<stdlib.h>
typedef struct
{
    char subject[50];
    int marks;
}student;
int main()
{
    int n,i;
    scanf("%d",&n);
    student *subjects=(student *)malloc(n *sizeof(student));
    if(subjects==NULL)
    {
        printf("Memory allocation failed");
        return 1;
    }
    for(i=0;i<n;i++)
    {
        scanf("%s %d",subjects[i].subject,&subjects[i].marks);
    }
    for(i=0;i<n;i++)
    {
        printf("%s  %d\n",subjects[i].subject,subjects[i].marks);
    }
    free(subjects);
    return 0;
}
```

## Output:

<img width="887" height="307" alt="654416979-6f033d42-fc07-4340-8952-689a1bdeea4f" src="https://github.com/user-attachments/assets/37cb182d-f539-4f0e-8219-e768b4161b01" />



## Result:
Thus, the program is verified successfully


# EXP NO:2 C PROGRAM FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION


## Aim:
To write a C program for passing structure as function and returning a structure from a function

## Algorithm 
1.	Define structure numbers with members a and b.
2.	Declare variable n of type numbers.
