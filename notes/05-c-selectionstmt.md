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


## The switch Statement

In programming, we often need to compare an expression against a series of values to determine which one it matches.

One way to do this is by using cascaded `if-else` statements. However, these can become lengthy and difficult to read when there are many conditions.

An alternative is to use the `switch` statement.

### Example Using Cascaded if-else Statements

```c
if (grade == 4)
    printf("Excellent");
else if (grade == 3)
    printf("Good");
else if (grade == 2)
    printf("Average");
else if (grade == 1)
    printf("Poor");
else if (grade == 0)
    printf("Failing");
else
    printf("Illegal grade");
```

### Equivalent Example Using switch

```c
switch (grade) {
    case 4:
        printf("Excellent");
        break;

    case 3:
        printf("Good");
        break;

    case 2:
        printf("Average");
        break;

    case 1:
        printf("Poor");
        break;

    case 0:
        printf("Failing");
        break;

    default:
        printf("Illegal grade");
        break;
}
```

### Explanation

When the `switch` statement is executed, the value of `grade` is compared against the case labels `4`, `3`, `2`, `1`, and `0`.

- If `grade` matches `4`, `printf()` displays `"Excellent"`.
- The `break` statement transfers control to the statement following the `switch`.
- If `grade` does not match any case label, the `default` case executes and displays `"Illegal grade"`.

A `switch` statement is often easier to read than a long cascaded `if-else` statement when comparing an expression against several constant values.

Depending on the compiler and the conditions, it may also be more efficient.

---

### General Syntax of a switch Statement

```c
switch (expression) {
    case constant_expression1:
        statements;
        break;

    case constant_expression2:
        statements;
        break;

    default:
        statements;
}
```

---

### Structure of a switch Statement

A `switch` statement consists of the following components:

#### 1. Controlling Expression

The keyword `switch` must be followed by an expression enclosed in parentheses.

The controlling expression must have an integer type, such as `int` or `char`.

Floating-point values and strings cannot be used directly as controlling expressions.

#### 2. Case Labels

Each case begins with a label of the form:

```c
case constant_expression:
```

A constant expression is an expression whose value can be determined at compile time.

For example:

- `5` is a constant expression.
- `10 + 5` is also a constant expression.

The constant expression in a case label must have an integer type. Character constants are also allowed.

Ordinary variables and function calls cannot be used as case labels.

#### 3. Statements

Each `case` label can be followed by one or more statements.

Unlike an `if` statement containing multiple statements, a `case` does not require braces to group its statements.

The `break` statement is commonly used to exit the `switch` after executing a matching case.

Without `break`, execution continues into the following statements, including those under subsequent case labels. This is called **fall-through**.

---

### Important Rules

1. Duplicate case values are not allowed within the same `switch` statement.
2. The order of case labels does not matter when selecting a matching case.
3. The `default` case is optional.
4. Each `case` label must contain an integer constant expression.
5. Multiple case labels can share the same group of statements.

---

### Multiple Case Labels

Only one constant expression can follow each `case` keyword.

However, several case labels can be placed before the same group of statements.

### Example

```c
switch (grade) {
    case 4:
    case 3:
    case 2:
    case 1:
        printf("Passing");
        break;

    case 0:
        printf("Failing");
        break;

    default:
        printf("Illegal grade");
        break;
}
```

### Explanation

- If `grade` is `4`, `3`, `2`, or `1`, the program displays `"Passing"`.
- If `grade` is `0`, the program displays `"Failing"`.
- If `grade` does not match any case, the program displays `"Illegal grade"`.

---

### Compact Form of Multiple Case Labels

To save space, programmers sometimes write multiple case labels on the same line.

```c
switch (grade) {
    case 4: case 3: case 2: case 1:
        printf("Passing");
        break;

    case 0:
        printf("Failing");
        break;

    default:
        printf("Illegal grade");
        break;
}
```

Both versions behave the same way.

---

### The default Case

A `switch` statement is not required to have a `default` case.

If the `default` case is missing and none of the case labels match, control passes to the statement following the `switch`.

**Note:** The `break` statement in the final `default` case is optional if no statements follow it inside the `switch`.







































