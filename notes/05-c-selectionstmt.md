# Selection Statements in C

Besides expressions, C has other types of statements. They mainly fall into three categories:

1. **Selection Statements:** Conditional statements such as `if`, `else if`, `else`, and `switch`.
2. **Iteration Statements:** Loop statements such as `while`, `for`, and `do-while`.
3. **Jump Statements:** Statements such as `break`, `continue`, `goto`, and `return`.

C also provides compound statements, expression statements, labeled statements, and the null statement.

---

## Logical Expressions

Logical expressions are used to evaluate conditions as either **true** or **false**.

In C, relational, equality, and logical operators are commonly used to create logical expressions.

C treats:

- `0` as false.
- Any non-zero value as true.

Comparison and logical operators produce `1` (true) or `0` (false).

---

## Relational Operators in C

Relational operators are used to compare values or expressions.

They can compare integer and floating-point values, including mixed numeric types.

Relational operators are left-associative and produce either `1` (true) or `0` (false).

| Symbol | Meaning |
| :--- | :--- |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal to |
| `>=` | Greater than or equal to |

---

## Equality Operators

Equality operators are used to check whether two values are equal or different.

Like relational operators, they are left-associative and produce either `1` (true) or `0` (false).

However, equality operators have lower precedence than relational operators.

| Symbol | Meaning |
| :--- | :--- |
| `==` | Equal to |
| `!=` | Not equal to |

---

## Logical Operators

C provides three logical operators: **AND**, **OR**, and **NOT**.

These operators are used to combine or reverse conditions and create more complex logical expressions.

Logical operators treat:

- Any non-zero operand as true.
- A zero operand as false.

They always produce either `1` (true) or `0` (false).

| Symbol | Meaning |
| :--- | :--- |
| `!` | Logical NOT (Negation) |
| `&&` | Logical AND |
| `\|\|` | Logical OR |

The logical NOT (`!`) operator is unary, while logical AND (`&&`) and logical OR (`||`) are binary operators.

### How Logical Operators Work

1. **`!expr`:** Produces `1` if `expr` is `0`; otherwise, it produces `0`.
2. **`expr1 && expr2`:** Produces `1` if both expressions are non-zero; otherwise, it produces `0`.
3. **`expr1 || expr2`:** Produces `1` if at least one expression is non-zero; otherwise, it produces `0`.

---

### Short-Circuit Evaluation

Both logical AND (`&&`) and logical OR (`||`) use **short-circuit evaluation**.

This means the left operand is evaluated first, and the right operand is evaluated only if necessary.

- **Logical AND (`&&`):** If the left operand is false, the right operand is not evaluated.
- **Logical OR (`||`):** If the left operand is true, the right operand is not evaluated.

### Example

```c
(i != 0) && (j / i > 0)
```

Normally, the logical AND operator evaluates the left operand (`i != 0`) first.

If `i` is non-zero, the right operand (`j / i > 0`) is also evaluated.

However, if `i` is `0`, the left operand becomes false.

Since logical AND requires both conditions to be true, the entire expression is false.

Therefore, C skips evaluating the right operand.

**Key Point:** Short-circuit evaluation prevents division by zero in this example because `j / i` is evaluated only when `i` is non-zero.


## The if Statement

The `if` statement is a conditional statement that allows a program to execute a statement based on the value of an expression.

### Syntax

```c
if (expression)
    statement;
```

The parentheses around the expression are mandatory.

### How an if Statement Works

1. The `if` statement evaluates the expression inside the parentheses.
2. If the expression produces a non-zero value, which C interprets as true, the statement is executed.
3. If the expression produces `0` (false), the statement is skipped.

### Example

```c
if (line_num == MAX_LINES)
    line_num = 0;
```

The statement `line_num = 0;` executes only if `line_num == MAX_LINES` is true (produces a non-zero value).

---

### Compound Statements

A compound statement allows multiple statements to be grouped together using curly braces (`{}`).

This is useful when we need to execute more than one statement after a condition.

### Syntax

```c
if (expression) {
    statement1;
    ...
    statementN;
}
```

### Example

```c
if (line_num == MAX_LINES) {
    line_num = 0;
    page_num++;
}
```

Here, both statements are executed if the condition is true.

---

## The else Clause

An `if` statement can also have an `else` clause.

The `else` clause is executed when the expression in the `if` statement is false (`0`).

### Syntax

```c
if (expression) {
    statement1;
}
else {
    statement2;
}
```

### Example

```c
if (i > j) {
    max = i;
}
else {
    max = j;
}
```

Here:

- If `i > j` is true, `max` is assigned the value of `i`.
- Otherwise, `max` is assigned the value of `j`.

---

## Nested if-else Statements

A nested `if-else` statement is an `if-else` statement placed inside another `if` or `else` block.

It is useful when multiple conditions need to be checked.

### Example

```c
if (i > j) {
    if (i > k)
        max = i;
    else
        max = k;
}
else {
    if (j > k)
        max = j;
    else
        max = k;
}
```

This example compares `i`, `j`, and `k` and stores the largest value in `max`.

---

## Cascaded if Statements

Cascaded `if` statements, also called **else-if chains**, are used to check multiple conditions in sequence.

They provide an alternative to nested `if-else` statements when several conditions need to be tested.

### Syntax

```c
if (expression1) {
    statement1;
}
else if (expression2) {
    statement2;
}
else if (expression3) {
    statement3;
}
else {
    statement4;
}
```

### Example

```c
if (n < 0) {
    printf("n is less than 0\n");
}
else if (n == 0) {
    printf("n is equal to 0\n");
}
else {
    printf("n is greater than 0\n");
}
```

### Explanation

1. If `n < 0` is true, the first block executes.
2. Otherwise, if `n == 0` is true, the second block executes.
3. If neither condition is true, the `else` block executes.

**Note:** In an `if-else if-else` chain, only the first matching branch is executed.

## The "Dangling else" Problem

In nested `if` statements, we must be careful about the **dangling else problem**.

For example:

```c
if (y != 0)
    if (x != 0)
        result = x / y;
else
    printf("Error: y is equal to 0\n");
```

In this example, it may not be clear which `if` statement the `else` belongs to.

The indentation suggests that the `else` belongs to the outer `if`.

However, in C, an `else` is always associated with the **nearest unmatched `if` statement**.

Therefore, in this example, the `else` belongs to the inner `if`, not the outer one.

To make the `else` belong to the outer `if`, we can use braces (`{}`).

### Corrected Example

```c
if (y != 0) {
    if (x != 0)
        result = x / y;
}
else {
    printf("Error: y is equal to 0\n");
}
```

**Key Point:** Using braces makes the relationship between `if` and `else` clear and helps avoid the dangling else problem.

---

## Conditional Expressions

Besides conditional statements, C also provides a **conditional operator** that allows us to choose between two expressions based on a condition.

The conditional operator consists of two symbols: `?` and `:`.

It is the only ternary operator in C, meaning it works with three operands.

### Syntax

```c
expr1 ? expr2 : expr3
```

It can be read as:

**"If expr1 is true, evaluate expr2; otherwise, evaluate expr3."**

### How It Works

1. First, `expr1` is evaluated.
2. If `expr1` is non-zero (true), `expr2` is evaluated.
3. If `expr1` is zero (false), `expr3` is evaluated.
4. The result of the conditional expression comes from the selected expression.

Only one of `expr2` or `expr3` is evaluated.

### Example

```c
int i, j, k;

i = 1;
j = 2;

k = i > j ? i : j;          // k is now 2
k = (i >= 0 ? i : 0) + j;  // k is now 3
```

### Explanation

In the first expression:

```c
k = i > j ? i : j;
```

- `i > j` is false because `1` is not greater than `2`.
- Therefore, `j` is selected.
- The value of `k` becomes `2`.

In the second expression:

```c
k = (i >= 0 ? i : 0) + j;
```

- `i >= 0` is true because `i` is `1`.
- Therefore, `i` is selected.
- The expression becomes `1 + 2`.
- The value of `k` becomes `3`.

---

### Using Conditional Expressions Instead of if-else

Conditional expressions can make code shorter, although they may sometimes make it harder to understand.

They are especially useful for simple conditions.

For example, instead of writing:

```c
if (i > j)
    return i;
else
    return j;
```

We can simply write:

```c
return i > j ? i : j;
```

Both forms return the greater of the two values.

---

### Using Conditional Expressions with printf()

Conditional expressions can also be used as arguments in function calls.

For example, instead of writing:

```c
if (i > j)
    printf("%d\n", i);
else
    printf("%d\n", j);
```

We can write:

```c
printf("%d\n", i > j ? i : j);
```

Both forms print the greater of the two values.

**Note:** Conditional expressions are also commonly used in certain kinds of macro definitions.













































