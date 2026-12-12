# python_functions

Small Python helper functions I reuse in other projects.

## What's here

| File | Function | What it does |
|---|---|---|
| `id_number_valudation.py` | `validate_idno(id_number)` | Checks a South African ID number. It must have 13 digits, start with a real date of birth (YYMMDD) and end with the correct check digit. Returns `True` or `False`. |
| `id_number_valudation.py` | `return_dob(id_number)` | Returns the date of birth from a valid ID number as `YYYY-MM-DD`, or `None` if the ID number is not valid. |

## Use

Copy the function into your project, or import it:

```python
from id_number_valudation import validate_idno, return_dob

if validate_idno("8001015009087"):
    print(return_dob("8001015009087"))  # 1980-01-01
```

Running the file directly checks the ID number written at the bottom of the file. Replace `"id goes here"` with the number you want to check.

Needs Python 3 only (standard library).
