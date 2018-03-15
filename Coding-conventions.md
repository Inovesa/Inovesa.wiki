# Comments

In header files, a Doxygen-syle comment block should be used to describe the purpose of what is defined

    /**
     * This is a function
     */
     void foo();

In the implementations, single- or multi-line comments can be used

    void foo()
    {
        // some integer
        uint32_t i = 0;
        
        /* The function bar() is just called as an example for commenting.
         * This code example has no meaning.
         */
         bar(i);
    }
