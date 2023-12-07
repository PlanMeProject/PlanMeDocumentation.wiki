# Overview
Most of the convention we will follow is based on the python's [PEP8](https://peps.python.org/pep-0008/) 
as it's a well-known convention among our team members.

## Code Formatting
Here are the decisions on the code format for our project:

### 4-Spaces Indentation
Our team agreed to use `4-spaces` for the intentions. 
> Editor Note: We've used `TAB` indentation before, but our IDE changed all our indentations to spaces even though we pressed `TAB`. Our team decided to change the indentation to space as most of our codes to this state were committed using this style.

### Line length >= 79 rule is not fully restricted
Lines are preferred to be >= 79 characters.
The restriction can be ignored in some cases if it increases the readability.

## Naming Convention
We will follow the PEP8 naming convention:
| Type               | Convention                | Example                |
|--------------------|---------------------------|------------------------|
| Variables/Functions| lowercase_with_underscores | `my_variable`, `calculate_total` |
| Constants          | UPPERCASE_WITH_UNDERSCORES | `MAX_VALUE`, `PI` |
| Classes            | CamelCase (CapWords)      | `MyClass`, `BankAccount` |
| Modules            | lowercase_with_underscores | `my_module.py`, `utils.py` |

## Inline Comments
The inline comments  must be two spaces from the code and after `#` leave one space before the comment
```py
result = num1 + num2  # Calculate the summation of num1 and num2
```

## Docstring and Type Hint
* All the public classes and functions must contain a descriptive docstring, describing the functionalities.
* **Sphinx docstring format** will be implemented as the main format.
* Python's type hint will be implemented instead of the Sphinx style type indicator (:type, :rtype).

### Example
```py
def add(num1: float, num2: float) -> float:
    """Add two numbers and return the result.

    :param num1: The first number.
    :param num2: The second number.
    :return: The sum of num1 and num2.
    """
```
### Example with Exception
```py
def divide(num1: float, num2: float) -> float:
    """Divide two numbers and return the result.

    :param num1: The first number.
    :param num2: The second number.
    :return: The division of num1 and num2.
    :raise: ZeroDivisionError: The num2 cannot be 0
    """
```

## Required Style Checker
* flake8
* coverage
* pylint-django
* pre-commit
* pydocstyle
* sphinxcontrib-napoleon

