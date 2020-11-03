# Yaml Expressions

Expressions can be used in many places where you need to specify a string, boolean, a list... The most common use of expressions is in conditions to determine whether a job or step should run.

```yaml
variables:
  a: ${{ <expression> }}
```

Another common use of expressions is in defining variables. Expressions can be evaluated at compile time or at run time. Compile-time expressions can be used anywhere; runtime expressions are more limited.

An expression can be a literal, a reference to a variable, a reference to a dependency, a function, or a valid nested combination of these.

## Literals

As part of an expression, you can use boolean, null, number, string, or version literals:

```yaml
variables:
  someBoolean: ${{ true }}
  someInteger: ${{ 1 }}
  someFloat: ${{ 1.2 }}
  someString: ${{ 'a b c' }}
  someVersion: ${{ 1.2.3 }}
```

## Variables
As part of an expression, you may access variables using this syntax:

`variables.MyVar`

In order to use property dereference syntax, the property name must:

- Start with a-Z or _
- Be followed by a-Z 0-9 or _

## Functions

The following built-in functions can be used in expressions.

### and

- Evaluates to `True` if all parameters are `True`
- Parameters: `2`
- Casts parameters to Boolean for evaluation
- Short-circuits after first `False`
- Example: `and(eq(variables.letters, 'ABC'), eq(variables.numbers, 123))`

### coalesce

- Evaluates the parameters in order, and returns the value that does not equal null or empty-string.
- Min parameters: `2`. Max parameters: `N`
- Example: `coalesce(variables.couldBeNull, variables.couldAlsoBeNull, 'literal so it always works')`

### contains

- Evaluates `True` if left parameter `String` contains right parameter
- Parameters: `2`
- Casts parameters to `String` for evaluation
-Performs ordinal ignore-case comparison
- Example: `contains('ABCDE', 'BCD')` (returns True)

### counter

- This function can only be used in an expression that defines a variable. It cannot be used as part of a condition for a step, job, or stage.
- Evaluates a number that is incremented with each run of a pipeline.
- Parameters: 2. prefix and seed.
- Prefix is a string expression. A separate value of counter is tracked for each unique value of prefix
- Seed is the starting value of the counter
- You can create a counter that is automatically incremented by one in each execution of your pipeline. When you define a counter, you provide a prefix and a seed. Here is an example that demonstrates this.

```yaml
variables:
  major: 1
  # define b as a counter with the prefix as variable a, and seed as 100.
  minor: $[counter(variables['major'], 100)]

steps:
- bash: echo $(minor)
```

The value of minor in the above example in the first run of the pipeline will be 100. In the second run it will be 101, provided the value of major is still 1.

If you edit the YAML file, and update the value of the variable major to be 2, then in the next run of the pipeline, the value of minor will be 100. Subsequent runs will increment the counter to 101, 102, 103, ...

Later, if you edit the YAML file, and set the value of major back to 1, then the value of the counter resumes where it left off for that prefix. In this example, it resumes at 102.

Here is another example of setting a variable to act as a counter that starts at 100, gets incremented by 1 for every run, and gets reset to 100 every day.

```yaml
jobs:
- job:
  variables:
    a: $[counter(format('{0:yyyyMMdd}', pipeline.startTime), 100)]
  steps:
  - bash: echo $(a)
```

Here is an example of having a counter that maintains a separate value for PRs and CI runs.

```yaml
variables:
  patch: $[counter(variables['build.reason'], 0)]
```

Counters are scoped to a pipeline. In other words, its value is incremented for each run of that pipeline. There are no project-scoped counters.

### endsWith

- Evaluates `True` if left parameter `String` ends with right parameter
- Parameters: `2`
- Casts parameters to String for evaluation
- Performs ordinal ignore-case comparison
- Example: `endsWith('ABCDE', 'DE')` (returns True)

### eq

- Evaluates `True` if parameters are equal
- Parameters: `2`
- Converts right parameter to match type of left parameter. Returns `False` if conversion fails.
- Ordinal ignore-case comparison for Strings
- Example: `eq(variables.letters, 'ABC')`

### format

- Evaluates the trailing parameters and inserts them into the leading parameter string
- Min parameters: `1`. Max parameters: `N`
- Example: `format('Hello {0} {1}', 'John', 'Doe')`
- Uses .NET custom date and time format specifiers for date formatting (`yyyy`, `yy`, `MM`, `M`, `dd`, `d`, `HH`, `H`, `m`, `mm`, `ss`, `s`, `f`, `ff`, `ffff`, `K`)
- Example: `format('{0:yyyyMMdd}', pipeline.startTime)`
- Escape by doubling braces. For example: format('literal left brace {{ and literal right brace }}')

### ge

- Evaluates True if left parameter is greater than or equal to the right parameter
- Parameters: `2`
- Converts right parameter to match type of left parameter. Errors if conversion fails.
- Ordinal ignore-case comparison for Strings
- Example: `ge(5, 5)` (returns True)

### gt

- Evaluates `True` if left parameter is greater than the right parameter
- Parameters: `2`
- Converts right parameter to match type of left parameter. Errors if conversion fails.
- Ordinal ignore-case comparison for Strings
- Example: `gt(5, 2)` (returns True)

### in

- Evaluates `True` if left parameter is equal to any right parameter
- Min parameters: `1`. Max parameters: `N`
- Converts right parameters to match type of left parameter. Equality comparison evaluates `False` if conversion fails.
- Ordinal ignore-case comparison for Strings
- Short-circuits after first match
- Example: `in('B', 'A', 'B', 'C')` (returns True)

### join

- Concatenates all elements in the right parameter array, separated by the left parameter string.
- Parameters: `2`
- Each element in the array is converted to a string. Complex objects are converted to empty string.
- If the right parameter is not an array, the result is the right parameter converted to a string.

### le

- Evaluates `True` if left parameter is less than or equal to the right parameter
- Parameters: `2`
- Converts right parameter to match type of left parameter. Errors if conversion fails.
- Ordinal ignore-case comparison for Strings
- Example: le(2, 2) (returns True)

### lt

- Evaluates True if left parameter is less than the right parameter
- Parameters: `2`
- Converts right parameter to match type of left parameter. Errors if conversion fails.
- Ordinal ignore-case comparison for Strings
- Example: `lt(2, 5)` (returns True)

### ne

- Evaluates `True` if parameters are not equal
- Parameters: `2`
- Converts right parameter to match type of left parameter. Returns `True` if conversion fails.
- Ordinal ignore-case comparison for Strings
- Example: `ne(1, 2)` (returns True)

### not

- Evaluates `True` if parameter is `False`
- Parameters: `1`
- Converts value to `Boolean` for evaluation
- Example: `not(eq(1, 2))` (returns True)

### notIn

- Evaluates True if left parameter is not equal to any right parameter
- Min parameters: `1`. Max parameters: `N`
- Converts right parameters to match type of left parameter. Equality comparison evaluates `False` if conversion fails.
- Ordinal ignore-case comparison for Strings
- Short-circuits after first match
- Example: `notIn('D', 'A', 'B', 'C')` (returns True)

### or

- Evaluates `True` if any parameter is `true`
- Parameters: `2`
- Casts parameters to Boolean for evaluation
- Short-circuits after first True
- Example: `or(eq(1, 1), eq(2, 3))` (returns True, short-circuits)

### startsWith

- Evaluates true if left parameter string starts with right parameter
- Parameters: `2`
- Casts parameters to String for evaluation
- Performs ordinal ignore-case comparison
- Example: `startsWith('ABCDE', 'AB')` (returns True)

### xor

- Evaluates `True` if exactly one parameter is `True`
- Parameters: 2
- Casts parameters to Boolean for evaluation
- Example: `xor(True, False)` (returns True)
