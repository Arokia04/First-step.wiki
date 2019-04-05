# What is Structure in C? 
      Structure is a collection of variables (can be of different types) under a single name.
### For example: 
You want to store information about a person: his/her name, citizenship number and salary. You can create different variables name, citNo and salary to store these information separately.

What if you need to store information of more than one person? Now, you need to create different variables for each information per person: name1, citNo1, salary1, name2, citNo2, salary2 etc.

A better approach would be to have a collection of all related information under a single name Person structure, and use it for every person.

Create structure variable
When a structure is defined, it creates a user-defined type. However, no storage or memory is allocated. To allocate memory of a given structure type and work with it, we need to create variables. 

Here's how we create structure variables:

`struct Person`
`{`
    `char name[50];`
    `int citNo;`
    `float salary;`
`};`

`int main()`
`{`
    `struct Person person1, person2, p[20];`
    `return 0;`
`}`

### Another way of creating a structure variable is:

` struct Person`
` {`
`    char name[50];`
`    int citNo;`
`    float salary;`
` } person1, person2, p[20];`
In both cases, two variables person1, person2, and an array variable p having 20 elements of type struct Person are created.

### Create structure variable
When a structure is defined, it creates a user-defined type. However, no storage or memory is allocated. To allocate memory of a given structure type and work with it, we need to create variables.

Here's how we create structure variables:
`struct Person { char name[50]; int citNo; float salary; };`

`int main() { struct Person person1, person2, p[20]; return 0; }`

### Another way of creating a structure variable is:
struct Person { char name[50]; int citNo; float salary; } person1, person2, p[20];

In both cases, two variables person1, person2, and an array variable p having 20 elements of type struct Person are created.

### How to Access members of a structure?
There are two types of operators used for accessing members of a structure.

1. Member operator(.)
2. Structure pointer operator(->) 

Suppose, you want to access salary of person2. Here's how you can do it:

person2.salary


