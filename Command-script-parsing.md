## Example

Command script example from the configuration file:

```toml
# litr.toml
build = "echo %{param}"
```

## Parsing

Simplified Backus–Naur form (**BNF** [[reference](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form)]):

```.properties
# Entry point:
script = statement | expression

statement = or_statement | if_statement;

expression = function
  | variable
  | literal;

literal = string;
string = "'" .* "'";

or_statement = if_statement "or" expression;

if_statement = (variable | function) expression;

function = function_name "(" (expression ("," expression)*)? ")";
function_name = alpha (alpha | digit)*;

variable = short_variable | long_variable;
short_variable = strict_alpha;
long_variable = strict_alpha (alpha | digit)+;

digit = 0-9;
alpha = A-Za-z_;
strict_alpha = A-Za-z;
```

**Legend:**
* `|` Or
* `()` Grouping
* `?` Optional
* `*` Repeat 0 to n times
* `+` Repeat 1 to n times

## Examples

```toml
# String literal
script = "%{'String'}"
```

```toml
# Variable
script = "%{parameter}"
```

```toml
# If-statement
script = "%{parameter 'String'}"
```

```toml
# Or-statement
script = "%{parameter 'Hello' or 'Bye'}"
```

After [#24](https://github.com/krieselreihe/litr/issues/24) is done also available:

```toml
# Function call
script = "%{fn()}"
```

```toml
# Function with parameters and statements
script = "%{fn1(var1, fn2()) 'First option' or fn3('Second option')}"
```