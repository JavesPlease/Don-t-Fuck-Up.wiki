# CODE STYLE

In the interest of neatness, readability, and ease of maintenance, the following rules should be observed while writing code for the project.

### BRACKETS

Brackets should be matched vertically, always. This creates an easy visual representation of scope and helps to prevent stupid errors.

    //example
    public void foo(int arg)
    {
        Console.WriteLine("The argument is {0}\n", arg);
    }

### Indenting

Every new scope should be indented by one tab. This helps to differentiate between scope and clearly show where variables do and do not exist. This also helps to reduce stupid errors.

    //example
    public void foo(int arg)
    {
        for(int i = 0; i < MAX_INT; i++)
        {
            if(i % 2 == 0)
            {
               Console.WriteLine("Easy to read means easier to maintain.\n");
            }
        }
    }

### Variable naming

- Always name your variables something meaningful! The one exception to this is in loops: using incrementers i, j, or k is fine because it is common practice and readily identifiable.
- Camel case should always be used. This helps to split variable names up in a way similar to spaces. 
- Hungarian notation should always be used with member variables. It is not necessary with local variables, and should be considered based on readability. This helps to keep typing and scope clear at all times.

Hungarian notation guide : 
m_ : member variable prefix
i  : integer
f  : float
d  : double
c  : char
s  : string
p  : pointer
b  : bool
o  : custom class, structure, or other object

    //example
    interface exampleClass
    {
        private int m_iMyInt;
        public int m_iMyInt
        {
            get
            {
                return m_iMyInt;
            }
            set
            {
                m_iMyInt = value;
            }
        }
    }

    class example : exampleClass
    {
        public void foo()
        {
            Console.WriteLine("My Int value is : {0}", m_iMyInt);
        }
    }