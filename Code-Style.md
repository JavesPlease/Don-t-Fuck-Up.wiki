# CODE STYLE

In the interest of neatness, readability, and ease of maintenance, the following rules should be observed while writing code for the project.

### BRACKETS

Brackets should be matched vertically, always. This creates an easy visual representation of scope and helps to prevent stupid errors.

    //example
    void foo(int arg)
    {
        printf("The argument is %d\n", arg);
    }

### Indenting

Every new scope should be indented by one tab. This helps to differentiate between scope and clearly show where variables do and do not exist. This also helps to reduce stupid errors.

    //example
    void foo(int arg)
    {
        for(int i = 0; i < MAX_INT; i++)
        {
            if(i % 2 == 0)
            {
               printf("Easy to read means easier to maintain.\n");
            }
        }
    }