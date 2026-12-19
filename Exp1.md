EXP NO:1 C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.

Aim:
To write a C program for array of structure to check eligibility for the vaccine person age above 6 years of age.

Algorithm:
1.	Declare structure eligible with age (integer) and n (character array)
2.	Declare variable e of type eligible
3.	Input age and name using scanf, store in e
4.	If e.age <= 6
-	Print "Vaccine Eligibility: No"
Else
-	Print "Vaccine Eligibility: Yes"
5.	Print details (e.age, e.n)
6.	Return 0
 
Program:
```
#include <stdio.h>

struct eligible {
    int age;
    char n[50];
};

int main() {
    int count, i;

    printf("Enter number of persons: ");
    scanf("%d", &count);

    struct eligible e[count];

    for (i = 0; i < count; i++) {
        printf("\nPerson %d\n", i + 1);
        printf("Enter name: ");
        scanf(" %49[^\n]", e[i].n);
        printf("Enter age: ");
        scanf("%d", &e[i].age);
    }

    printf("\n--- Vaccine Eligibility Report (Age > 6) ---\n");
    for (i = 0; i < count; i++) {
        printf("Name: %s | Age: %d | ", e[i].n, e[i].age);
        if (e[i].age <= 6) {
            printf("Vaccine Eligibility: No\n");
        } else {
            printf("Vaccine Eligibility: Yes\n");
        }
    }

    return 0;
}
```

Output:

Enter number of persons: 3

Person 1
Enter name: Ananya
Enter age: 12

Person 2
Enter name: Aarav
Enter age: 5

Person 3
Enter name: Meera
Enter age: 6

--- Vaccine Eligibility Report (Age > 6) ---
Name: Ananya | Age: 12 | Vaccine Eligibility: Yes
Name: Aarav  | Age: 5  | Vaccine Eligibility: No
Name: Meera  | Age: 6  | Vaccine Eligibility: No


Result:
Thus, the program is verified successfully.
