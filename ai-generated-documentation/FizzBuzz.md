![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## FizzBuzz.java Documentation

**1. Overview:**

This Java program implements the classic "FizzBuzz" programming challenge. It iterates through numbers from 1 to 20 and prints:

* "Fizz" if the number is divisible by 3
* "Buzz" if the number is divisible by 5
* "FizzBuzz" if the number is divisible by both 3 and 5
* The number itself otherwise.

**2. Package/module name:**  None specified (default package)

**3. Class/file name:** FizzBuzzAnswer.java

**4. Detailed Documentation:**

- **main(String[] args):**
    - **Description:** This is the entry point of the program. It iterates through numbers from 1 to 20 and prints the appropriate output based on the divisibility rules.
    - **Parameters:** `args`: An array of strings representing command-line arguments (not used in this program).
    - **Return Values:** None.
    - **Important Logic:**
        - Uses a `for` loop to iterate from 1 to 20 (inclusive).
        - For each number `i`, it checks for divisibility by 3 and 5 using the modulo operator (`%`).
        - If divisible by both 3 and 5, prints "FizzBuzz".
        - If divisible by only 3, prints "Fizz".
        - If divisible by only 5, prints "Buzz".
        - Otherwise, prints the number itself.

**5. Pseudo Code:**

```
// Class: FizzBuzzAnswer

// Method: main(String[] args)
  1. Initialize a counter variable `i` to 1.
  2. While `i` is less than or equal to 20:
    - Check if `i` is divisible by both 3 and 5 (using modulo operator `%`).
      - If true, print "FizzBuzz".
    - Otherwise, check if `i` is divisible by 3.
      - If true, print "Fizz".
    - Otherwise, check if `i` is divisible by 5.
      - If true, print "Buzz".
    - Otherwise, print the value of `i`.
    - Increment `i` by 1.



```

**Dependencies and Libraries:**

* This program does not rely on any external libraries. It utilizes standard Java functionalities.


