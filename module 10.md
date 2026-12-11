# EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST.

## Aim:
To write a C program to search a given element in the given linked list.

## Algorithm:
1.	Define the structure for a node in a linked list.
2.	Define the search function to find a specific character in the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the search function and perform other linked list operations as needed.
 
## Program:

```
struct Node{
    int data; 
    struct Node *next;
}*head;

void search(int data)
{
    struct Node *ptr;
    int item=data,i=0,flag;
    ptr=head;
    if(ptr==NULL)
    {
        printf("Empty List\n");
    }
    else
    {
        while(ptr!=NULL)
        {
            if(ptr->data==item)
            {
                printf("item %d found at location %d",item,i+1);
                flag=0;
            }
            i++;
            ptr=ptr->next;
        }
        if(flag!=0)
        {
            printf("Item not found\n");
        }
    }
}
```

## Output:

<img width="975" height="667" alt="437943642-8476216d-a7ee-4590-a510-3de520a36df3" src="https://github.com/user-attachments/assets/45a65aff-0172-4f25-a61b-3340df5b3765" />


## Result:
Thus, the program to search a given element in the given linked list is verified successfully.

# EXP NO:17  PROGRAM TO INSERT A NODE IN A LINKED LIST.

## Aim:
To write a C program to insert a node in a linked list.

## Algorithm:
1.	Define the structure for a node in a linked list
2.	Define the insert function to insert a new node with character data at the end of the linked list.
3.	Initialize the head of the linked list as needed.
