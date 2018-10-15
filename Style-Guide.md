Code newly added to Inovesa should adhere to this style guide.

# Naming

## Classes/ Types

Class names are typically **CamelCased**. When they contain abbreviations, these are all capital (e.g. **RFKickMap**). The same also applies for other type names.


## Files

Files are named after the class they contain and put to the appropriate directory. Ending is cpp/hpp for headers and implementations, respectively (e.g. **inc/SM/RFKickMap.hpp**, **src/SM/RFKickMap.cpp**).


## Function / Methods

Function names are **camelCased**. Private function names have two leading underscores, protected ones one leading underscore. The same applies for method names.

Method names should reflect what they do; function names should reflect what they return.


## Variables

Variable names are **under_scored**. Private variables have two leading underscores, protected ones one leading underscore.

# Structure

## Indentation

Per indentation level, 4 spaces are used. If there is sufficient space, continuation lines should align wrapped elements vertically. Otherwise, a hanging indent without arguments on the first line and further indentation should are used to clearly distinguish the lines as continuation lines.


## Braces

The style of braces varies, depending on their use. For headers:

    namespace vfps
    { // newline and no intent for namespaces
    
    class ExampleClass
    { // newline and no intent for class definitions
    public:
        const std::string& str() const;
        
        // newline and intent for single-line inline implementations
        inline const char* c_str() const
            { return str().c_str(); }
    };
    } // namespace vfps


And for the implementation:

    vfps::ExampleClass::str()
    { // newline and intent in next line for implementations
        std::string rv;
        if (condition) { // cuddled opening braces in the program flow
            rv = "True";
            some_counter++;
        } // closing braces go in their own line
        else { // braces should also be used for single-line if statements
            rv = "False";
        }
        return rv;
    }


## Comments

In header files, a Doxygen-syle comment block should be used to describe the purpose of what is defined

    /**
     * @brief This is a function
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
