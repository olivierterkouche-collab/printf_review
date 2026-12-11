# Printf Review

- This is a review of the printf program we did as a group.
- The Git-hub repository link of the program is the following :
	- https://github.com/bradley-richez/holbertonschool-printf.git

# Context

## Contributors

- Bradley Richez
- Nga Abena Georges
- Terkouche Olivier

## Objective

- Make a printf equivalent on our own while respecting a set of constraints.
- Our printf should :
  - Print a string given as a parametter
  - Be able to recognise flags for 5 distinct cases :
    - `"%c"` - a char varriable - task 0
    - `"%s"` - a string - task 0
    - `"%%"` - indicator to just print "%" - task 0
    - `"%d"` - an int varriable - task 1
    - `"%i"` - a base 10 number - task 1
  - Be able to transform these flags with the variable they reffer to in the final string we print.
  - Be able to take as many parametters as necessary to handle these flag calls.

## Constraints

- All the files will be compiled on Ubuntu 20.04 LTS using gcc, using the options -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format *.c
- All the files should end with a new line
- A README.md file, at the root of the folder of the project is mandatory
- Your code should use the Betty style. It will be checked using betty-style.pl and betty-doc.pl
- You are not allowed to use global variables
- No more than 5 functions per file
- The prototypes of all your functions should be included in your header file called main.h
- All the header files should be include guarded
- Authorized functions and macros :

    - `write (man 2 write)`
    - `malloc (man 3 malloc)`
    - `free (man 3 free)`
    - `va_start (man 3 va_start)`
    - `va_end (man 3 va_end)`
    - `va_copy (man 3 va_copy)`
    - `va_arg (man 3 va_arg)`

## Organisation

- Each contributor has it's own branch on the Repo he can work on alone.
- We reunite regularlly to work together, review what was done and merge to the main / solve enventual conflicts.

## IA usage documentation

- Used holberton school assistant to better decrypt checker errors and missunderstood parts of the project demands.

# Program overview

## Context

- This global first view of the program will be about the printf in the repository linked in the begining of this file.
- We will go throught the program using this structure :
    - file
    - functions

## Overview

### file _printf.c

#### function _printf

- This file represents the core of our printf program. It contains only one function `_printf` that has `int _printf(const char *format, ...);` for prototype.
This is the function called by the user (ex : `_printf("Hello World I like %s", "apples");`).
It is both the start and end point of our program.
As we can see in the prototype it has a defined parametter `format` that is a pointer to a char string. And an elipsis bacause this is a varriadic function.

- Our function creates 5 varriables locally:

	- `va_list args` Represents the list of arguments that comes after the defined ones, like format in our case.

	- `dispatcher_t flag` A variable of type `dispatcher_t` a structure we made to hold the character of our flag and the function needed in the context, `flag` in this case holds the character after a call to `%` the character we use to spot flags.

	- `int printsum` Initialized to 0 this is a value we increment and pass to the handler functions to compute the number of printed bytes.

	- `int i` An index we use a little later in a for loop designed to find the caracter we use as a flag for our différent cases.

	- `int nullflag` Is used in our guard to avoid flags equal to `'\0'`.

- Now let's review the function code in itself

- First we have the guards
	- First guard handle cases where `format` is `NULL` to avoid dereferencing a `NULL` pointer if it is the case returns `-1`.
	- Second guard uses the return of `null_flag(format)` function to determine if there is an instance of a `NULL` flag in format.

- Then comes the call to `va_start` initializing the variadic list to it's begining before use.

- After that comes the main part of our function, a for loop that scans the characters of `format` and either prints them or if the flag specifier `'%'` is found calls the `dispatcher` to find the right `handler` function to handle the situation. If the flag is unknown our printf just prints the flag specifier and the character after like they were regular characters. During all these steps we make sure to pass and increment variable `printsum` so it stays equal to the total number of printed bytes.

- For the last part we just call `va_end` to close and clean our list and then we return `printsum` that will be equal to the number of printed bytes.

### file _dispatcher.c

- This file also contains only one function `_dispatcher`.
- Prototype : `int (*dispatcher(char s))(va_list, int);`

#### function _dispatcher

- The role of this function is to match a given flag to it's function.

- This functions declares 2 local varriables :
	- `dispatcher_t list[]` : A list of type `dispatcher_t` each adress containing a flag character and it's associated function name. The list ends with `{'\0', NULL}` so if no matches are found when calling dispatcher we can get out of the function.
	- `int i` an index we use to itérate throught `list`.

- The function uses a while loop comparing the character given in parametter to the list using `list[i].flag` when a match is found returns the associated function with `list[i].handler` or `NULL` if no matches are found.

### file _handler.c

- The handler functions are the ones we call to handle each flag so they are replaced with the value that should be printed instead.

- This file contains 4 functions:

	- `case_c` : Used to insert a character.

	- `case_str` : Used to insert a string of characters.

	- `case_per` : Used if we need to print `'%'` without it being a flag to insert a variable.

	- `case_int` : used to insert integer numbers.

- Prototypes:

	- `int case_c(va_list args, int sum);`

	- `int case_str(va_list args, int sum);`

	- `int case_per(va_list args, int sum);`

	- `int case_int(va_list args, int sum);`

- Since we made this 4 functions so they can all be pointed by the function `_dispatcher` they share the same arguments.

- Arguments:

	- `va_list args`: We pass the list of variadic arguments initialized in `_printf` to get the varriable we are supposed to insert.

	- `int sum`: The value we increment to compute the final number of printed bytes passed here because we write in the function.

#### function case_c

- Local variables:

	- `char letter`: Holds the char type parametter we want to insert.

- First we give `letter` the value of the parametter we want to insert with `va_arg(args, int)` we put `int` in the parametter because in `va_arg` the `char` type is promotted to `int`.

- Then we use `write` to print it increment our print counter by 1 and return the counter value.

#### function case_str

- Local variables:

	- `char *str`: Holds the string of char type parametter we want to insert.

	- `int len`: Holds the lenght of the string we have to print

- First we give `str` the value of the parametter we want to insert using `va_arg(args, char *)`

- Then we have guard printing `(null)` if the given string is `NULL` and adding 6 to `sum` since we print 6 characters.

- After that we compute the lenght of the string using `_strlen` function. Then we print the string using `write`, we add len to sum to keep track off the total printed bytes before returning the updated sum of them.

#### function case_per

- This case is really simple we just print `'%'` using `write` and then increment `sum` by 1 before returning it.

- Note on this case we put `__attribute__((unused))` after `va_list args` argument since we need it for the function pointer but we do not actually use it in the function.

#### function case_int

- Local variables:

	- `int num`: The `int` we want to replace our flag with.

	- `int len`: The number of digits composing our number +1 if the number is negative.

	- `char *str`: A pointer to an allocated memory space containing our `int` value converted into a `char string`.

- First we give num it's value by calling `va_arg(args, int)`.

- Then we compute the lenght given to `len` using function `itoa_len`.

- After that we call `_itoa` the function that does the heavy lifting of turning an `int` into a `string`.

- This done since `_itoa` allocates memory on the heap we add a guard to make sure it suceeded, if it did not we print `Error, memory allocation failed.` and add 32 to `sum` before returning it.

- Lastly we print the resulting string using `write` then `free(str)` to avoid a memory leak since the pointer we used it in completed it's job and is about to be erased at the return. Then we add len to sum before returning it.

### file _support_functions.c

- This file contains all functions that are not part of the main logic of the printf but are called by other files functions to be able to opperate as intended.

- This file contains 5 functions:

	- `_strlen`: Computes the lenght of a given `string`.

	- `_itoa`: Converts an `int` to a `string`.

	- `_rev_string`: Reverses the content of a `string`.

	- `itoa_len`: Gives the number of digits of an `int` +1 if the number is negative. 

	- `null_flag`: Searches for `NULL flags` in a `string`.

- Prototypes

	- `int _strlen(char *s);`

	- `char *_itoa(int num, int len);`

	- `void _rev_string(char *s);`

	- `int itoa_len(int num);`

	- `int null_flag(const char *format);`

#### function _strlen

- Parametters

	- `char *s`: the string we compute the lenght of.

- Local variables:

	- `int i`: The index we increment to moove throught the `string` adresses.

	- `int strilen = 0`: The counter incremented to compute string lenght.

- This function is made of a for loop going throught the given `string` adresses stoping at `'\0'` incrementing `strilen` variable at each loop then returns `strilen`.

#### function _itoa

- Parametters:

	- `int num` The `int` we convert.

	- `int len` The number of digits composing our number +1 if `int` is negative.

- Local variables

	- `char *itoanum` A pointer to an allocated memory space in the heap that will contain the result of the function convertion.

	- `int i = 0` Value we increment to go throught itoanum pointer memorry block adresses.

	- `int temp = num`: Holds a copy of the original num value.

- First step we allocate the memorry block that will contain the `string` once we converted our `int` value. Since we allocate memory we also add a guard in case it fails that returns `NULL` if allocation failed.

- If num is equal to `0` we just add `'0'` at adress `0` then increment i.

- If it is not `zero` we have 2 cases but the main logic stays the same a loop where we get the last digit and add `48` to it to make it it's `ASCII` equivalent then divide by 10 rince and repeat. In case of a negative number after computing the modulo 10 we multiply by -1 since this order is `INT_MIN` proof, Lastly we increment `i` to go to the next adress of our memory block.

- Then comes a condition that adds a `'-'` to our memory block in case the number is negative before incrementing `i`.

- Lastly we add a `'\0'` at the last adress of our memory block to end the string before calling function `_rev_string` to put our freshly made string in the right order before returning the pointer to it's memory block.

#### function _rev_string

- Parameters

	- `char *s`: The `string` we reverse.

- Local variables

	- `int len = _strlen(s)`: Calls `_strlen` do determine the lenght of the parametter `string`

	- `char temp`: Holds the value of the first character we replace to be able to replace the sceond.

	- `int i`: Index incremented to go throught the `string` adresses.

- We use a for loop that goes throught half the number of adresses eatch time switching `s[i]` and `s[(len - 1) - i]`

- Function being of `void` type it returns nothing.

#### function itoa_len

- Parameters

	- `int num`: The number whe want the lenght of.

- Local variables

	- `int len = 0`: The value we increment to get the lenght of the number.

	- `int temp = num`: A copy of num initial value.

If num is not 0 we loop incrementing `len` and dividing num by 10 to know how many digit compose the given int then adds one more to `len` if the number is negative. If `temp` is equal to 0 we just set `len` to 1. Lastly we return `len`.

#### function null_flag

- Parametters

	- `const char *format`: The defined parametter `string` of or `printf`

- Local variables

	- `int i`: An index we increment to go trought `format`. 

- We go throught each adresses loking for `"%\0"` if found we make sure we are not on adress 0 so `format[i - 1]` does not risk an invalid read and that `format[i - 1]` isn't equal `'%'` to avoid considering the valid case `"%%\0"` like an error.

- In case of a NULL flag we return 1 else we return 0.

#### header file main.h

- Contains the prototypes of all functions of the program.

- Also contains the déclaration of `struct dispatcher` aliased `dispatcher_t` containing:

	- `char flag`: The character a flag is called with.

	- `handler`: A pointer to a handler function.

## Selected Focus Area

- For the focus Area I selected the folowing subject:

    - Output Buffering & Write Optimization Buffer size decisions, flushing strategy, number of write calls, trade-offs.

- I selected this topic because I think it is the main flaw of the program and the root cause for other weaknesses.

## Focus Area

### Observations

- The main weakness of the program is that while functionnal, it calls for `write` on every character of `format` one after the other.

- The only time where it doesn't is for the inclusion of parametters where it uses one `write` for the all parametter regardless of type and lenght using `write` to print only when the full piece of data is ready to be printed.

- This makes for a slow and ineficient program even if functional since the amount of `write` calls is allways: `(number of format characters - (the 2 characters of the convertion specifiers * the number of known specifiers in format) + the number of variadic arguments)` witch is a lot.

- It also brings other design weaknesses like the impossibility to print nothing and return an error code if said error cannot be guarded at the begining of the program. I take for example the handeling of malloc fails for `case_int`.

```
/* _itoa part */
itoanum = malloc(sizeof(char) * (len + 1));
	if (itoanum == NULL)
		return (NULL);

/* case_str part */
str = _itoa(num, len);
	if (str == NULL)
	{
		write(1, "Error, memory allocation failed.", 32);
		sum += 32;
		return (sum);
	}
```
- Like seen here instead of returning an error value we just insert an error message in the output.

- Therefore if I had to do this project again I would change it's structure by: 

    - First computing the lenght of my final string using `format` with conditions to substract the characters of known conversion specifiers, then use a `va_copy` so I can go throught all my arguments to compute their lenght and add them to my total. After that I would call `va_end` on the copy to clean this list.

    - Second I'll allocate a number of bytes according to my logic and use the pointer to it with my pre existing logic to fill this space with `format` and my parametters.

    - Then and only then I would use `write` to print the whole string and store it's return value to make it the return value of our printf since it represents the number of printed bytes.

    - Before the return and after the print we call `va_end` on our list and free the allocated space.

## AI Prompt

- I'll do a prompt in 2 times

    - First giving the context:
    Here is a code I need you to keep in memory, I'll ask you questions about it after and you will need it as context.
    Then I add the code separated file by file.

- Answer of this prompt:
    ```
    Got it! I'll use the code you provided as context for the rest of this conversation.

    I have the following files in context:

        _dispatcher.c — Handles flag detection and function dispatching.

        _handler.c — Implements %c, %s, %%, %d, and %i.

        _printf.c — Main implementation of your custom _printf function.

        _support_functions.c — Contains _strlen, _itoa, _rev_string, itoa_len, and null_flag.

        main.h — Struct definition and function prototypes.

    I'll refer to your exact implementation when answering questions, debugging, explaining functions, identifying bugs, or suggesting improvements.

    One note: I can use it throughout this conversation, but I can't save it to persistent memory across separate chats.

    Ready for your questions!
    ```

- Then the analyse prompt:
    ```
    Context the program I gave you.

    I would like you to give me feedback about it on the folowing topics
    Code structure and readability
    Logical correctness
    Memory safety and low-level concerns
    Edge cases and undefined behavior
    Efficiency and architectural decisions

    However I do not want you to:
    rewrite code
    optimize code
    or automaticly fix the issues

    Try to make you answer as concise and easily understandable as possible.
    ```
- I ended up adding a third prompt for Focus Areas, it goes like so:
    ```
    Context : still the same program

    Can you now make me a consise paragraph focusing solely on in-depth feedback about this topic:

    Output Buffering & Write Optimization Buffer size decisions, flushing strategy, number of write calls, trade-offs.

    However I still do not want you to:
    rewrite code
    optimize code
    or automaticly fix the issues
    ```
## AI-Assisted Code Review

### Overall review

Code review – Custom _printf implementation

Overall, your project has a good structure. You separated the responsibilities into different files, used function pointers for flag dispatching, and implemented your own integer-to-string conversion.

However, there are some logical issues and edge cases worth addressing.

### 1. Code structure and readability

What works well:

- Responsibilities are separated into logical files.

- dispatcher_t makes the relationship between format flags and handler functions clear.

- Each handler has a specific responsibility.

- Function documentation follows a consistent format.

- Function prototypes are centralized in main.h.

Areas of concern:

- Some function descriptions contain copy-paste mistakes. For example, case_str, case_per, and case_int all describe handling flag c.

- Some comments contain spelling mistakes, which slightly reduce readability.

- Including <unistd.h>, <stdarg.h>, and <stdlib.h> in files where not all are needed creates unnecessary dependencies.

### 2. Logical correctness

There are several behaviors worth examining:

- Unknown format specifiers: When an unsupported flag is encountered, _printf prints % but does not consume the following character. For example, %x produces %x rather than the standard printf behavior.

- Trailing percentage signs: Your null_flag function rejects a format ending in %. This is a deliberate behavior, but worth comparing with your project's expected requirements.

- Consecutive percentage signs: null_flag has some questionable behavior with sequences such as %%%.

- Integer conversion: Your _itoa implementation handles positive and negative integers, but the minimum integer value (INT_MIN) deserves special attention.

### 3. Memory safety and low-level concerns

- Memory allocation: _itoa checks whether malloc fails, which is good.

- Memory release: case_int correctly frees the allocated string after printing it.

- String pointers: case_str correctly handles a NULL pointer.

- Integer conversion: _itoa performs arithmetic on signed integers. Negating or manipulating INT_MIN can cause signed integer overflow, which is undefined behavior.

- Write operations: Your handlers do not check the return value of write(). Consequently, write failures or partial writes can go unnoticed.

### 4. Edge cases and undefined behavior

| Input or situation | Potential issue |
| --- | --- |
| `INT_MIN` with `%d` | Signed integer overflow |
| `"%%%"` | Unexpected handling of consecutive % |
| `"%x"` | Unsupported specifier behavior |
| `"%"` | Returns -1 |
| `NULL` string with `%s` | Correctly prints `(null)` |
| Empty string with `%s` | Should print nothing |
| Very long strings | No explicit handling of partial writes |
| Invalid format ending in `%` | Rejected before processing |

- One additional concern: case_c retrieves an int from the variadic arguments and converts it to char. This is appropriate for ordinary character arguments after integer promotion, but values outside the representable range of char require attention.

### 5. Efficiency and architectural decisions

#### Positive decisions:

- Using a dispatcher table is a clean architectural choice.

- Function pointers avoid a long chain of conditional statements.

- Each handler manages its own output and character count.

- Your integer conversion avoids relying on standard conversion functions.

#### Potential drawbacks:

- Every integer conversion requires dynamic memory allocation through malloc.

- Each character is printed using a separate write() call in _printf.

- The dispatcher table is recreated locally every time dispatcher() is called.

- The program currently supports only five format specifiers, limiting its functionality compared with standard printf.

### 6. Conclusion

| Category | Assessment |
| --- | --- |
| Code structure | Good |
| Readability | Good, with minor documentation issues |
| Logical correctness | Some important edge cases |
| Memory safety | Generally good, but integer overflow is a concern |
| Edge-case handling | Needs further testing |
| Efficiency | Reasonable for a small project |
| Architecture | Good foundation |

The IA overall opinion: This is a solid starting implementation of a custom printf. Your separation of concerns and use of function pointers demonstrate good understanding of C programming concepts.

The most important areas to investigate are INT_MIN handling, consecutive percentage signs, unsupported format specifiers, and the return values of write().

I would prioritize understanding these issues before considering any changes to the implementation.

### 7. Focus Area

- Write calls: Every ordinary character in the format string triggers a separate write() call, increasing system-call overhead.

- Inconsistent strategy: case_str and case_int write their output in a single call, unlike the character-by-character approach in _printf.

- Buffering: No output buffer is implemented, meaning characters are not accumulated before being written.

- Flushing: There is no explicit flushing strategy, as output is sent directly to the file descriptor.

- Trade-offs: This approach keeps the implementation simple but sacrifices efficiency when handling large outputs.

- Error handling: Return values from write() are not checked, meaning partial writes and failures can go unnoticed.

## Analysis and critique of AI FeedBack

- My IA assisted feedback is better than mine in the fact that it did manage to focus on the relevant topics of analysis and being more consise, while mine was just a long description of the program that did go off topic at times.

- It also brings to the table weaknesses I did not see in the first place, like my null flag guard not behaving as intended in the case `"%%%"`

- But mine has one advantage over it in the sens that I do not add irrelevant concerns like the `INT_MIN` case risking signed integer overflow, that is properly handled in the code. 

## Reflexion on AI as reviewer

### Pros

- It is undeniable IA is a wonderfull reviewing tool in a context where you can back up it's output with decent knowledge of the subject, additional research or both.

- If we compare my first overview and the IA assisted version, The AI assisted version is more consice goes straight to the point of annalysing the structure, it's strenght and weaknesses. Where my own was longer and just reviewed all the code function by fonction omiting important details about it's iner working.

### Cons

- It affirms with assurance but sometimes can put amphasis on irrelevent things, for instance in several parts of the AI assisted review it talked about a possible signed int overflow, reffering to that part of the code.

```
while (num != 0)
	{
		if (num < 0)
			itoanum[i] = ((num % 10) * -1) + 48;
		else
			itoanum[i] = (num % 10) + 48;
		num = num / 10;
		i++;
	}
```

But as we can se we comute modulo 10 before making the numer positive so the risk is allready guarded.

I even had it confirm this fact by asking :
```
Context the same program

isn't doing the negative to positive convertion after performing the modulo 10

if (num < 0)
	itoanum[i] = ((num % 10) * -1) + 48;

enought of a guard to deal with signed integer overflow risk?
```

It then answerd me this
```
Yes, your approach avoids the INT_MIN negation overflow problem. My previous feedback identifying _itoa as vulnerable to this particular issue was incorrect. Your implementation handles this aspect safely.
```

## Conclusion

- IA is a tool I should definitly use more to support my work, doing so I could have spotted weaknesses that did go under the radar.
- I was scared that using it would make me rely on it too much but this project proved me that used responsibly and with a good knowledge backup it is a fantastic support tool.
- I might start using it more as a first intent reviewing tool to study my pojects codes with an additionnal perspective, while keeping in mind that it may be flawed at times.