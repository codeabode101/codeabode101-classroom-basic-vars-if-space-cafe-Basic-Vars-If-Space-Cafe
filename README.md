✏️ **Title:** Java Space Café – Customer Order Checker (Integer Edition)

🎯 **Objective:**
Practice using `print`, `println`, `printf`, `Scanner`, and `if/else` with **only integer math** to take orders and give totals.

🧠 **Concepts Involved:**

* `print` vs `println` vs `printf`
* Reading integers and strings with `Scanner`
* `if` and `else` for decision making
* Basic integer calculations

🕒 **Estimated Time:** 20–30 minutes

🛠 **Instructions:**

You are the cashier at the **Java Space Café**. Your mission: take an order, check the stock, and give the total — all in integers!

1. **Set up your Scanner:**

   * Create a `Scanner` object for user input.

2. **Ask for the customer's name:**

   * `print`: `"Welcome to Java Space Café! What's your name? "`
   * Store in a `String` variable.

3. **Show the drink menu:**

   ```
   1. Space Latte - $5  
   2. Meteor Mocha - $6  
   3. Cosmic Cappuccino - $4  
   ```

   * Use `print`: `"Please enter the number of your choice: "`
   * Store in an `int` variable.

4. **Ask how many they want:**

   * `print`: `"How many would you like? "`
   * Store in an `int` variable.

5. **Check the stock (max 3 drinks):**

   * If quantity > 3 → `println`: `"Sorry, we only have 3 of that drink available."`
   * Else, decide price per drink using `if/else` based on their menu choice.

6. **Calculate the total (integers only):**

   * Multiply quantity by the drink’s price.
   * Store result in an `int` variable.

7. **Show the order summary:**

   * Use `printf` (integer placeholders only):
     `"Order for %s: %d x %s — Total: $%d"`

💡 **Challenge Extension:**

* If the customer orders **exactly 3 drinks**, give one for free (calculate as if they only paid for 2).
* If the customer’s name is `"Buzz"` or `"Neil"`, print: `"Space Hero Discount Applied!"` and subtract \$2 from the total (but not below \$0).

✅ **Submission Instructions:**
Save your Java file as `SpaceCafe.java` and send it to your mentor.
