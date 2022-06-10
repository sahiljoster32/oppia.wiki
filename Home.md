## Why do we use Type Annotations?

Type Annotations are a new feature added in [PEP 484](https://www.python.org/dev/peps/pep-0484/) that allow for adding type hints to variables. They give information about types of variables to someone who is reading the code. This brings a sense of statically-typed control to the dynamically typed Python. Though Python ignores these type hints during code execution, third-party libraries can be used to statically type-check the codebase.


## When to add type annotations
We use mypy to type check the backend part of our codebase. A file becomes eligible for type checking if it falls under one of the following 3 cases:
1. If a **new file** is being added, it must be fully type annotated and hence type checked.
2. If an **already type annotated file** is being updated, then the updated code must also have type annotations.
3. If you are adding type annotations to a currently **non type-annotated file**, then make sure to fully type annotate it, and remove it from the mypy denylist.

### Mypy Denylist - Important Note!
Currently we are in the process of adding type annotations the whole codebase. We maintain a denylist called `NOT_FULLY_COVERED_FILES` inside `scripts/run_mypy_checks` - it holds the list of files/folders for which we want to skip mypy type checking. When you add/modify files, make sure to **remove the file(s) eligible for type checking from this denylist if you have fully type annotated them**, otherwise it won't be considered for type checking, and the file might be even left with incorrect annotations.

## Running MyPy check script

Mypy checks script (`scripts/run_mypy_checks.py`) is the script used to run our mypy type checks.

It has two modes of running:

1. `python -m scripts.run_mypy_checks`\
  This runs the type checks on all the type annotated files in the codebase.
2. `python -m scripts.run_mypy_checks --files path/file1.py path/file2.py`\
  This runs the type checks on the files specified, i.e., file1 and file2.

**Note:**
- [Helpful trick for faster runs]`python -m scripts.run_mypy_checks --skip-install` can be used to skip installation of third party libraries. Please use the `--skip-install` flag **only** when you already have all the third party libraries installed.


## Adding type annotations

Once you've figured whether or not to add type annotations to a file, follow these steps. Here the method is simply to figure out types of the variables and mention them according to the syntax.

### Steps to add type annotations to a file:

**Note**: Test file should **always** be type annotated along with the main code file (if the latter one is going to be fully annotated).

1.  Run mypy type checks on the main code file you are trying to annotate. This will give the errors. (Either use the `--files` version or use the normal version but ensure that the file is removed from mypy denylist)
2.  Start solving these errors one by one.
3.  Let’s say a function is not type annotated, you should first look at the function arguments and the return value. Try to get information of the types from the function docstring, test file, function code and function usage. Let’s say in the example given below, where we have a function to take two integers and convert them to string and return the concatenated string, you can figure out from the function code that the return type will be a string. The type of the arguments can be figured out by taking a look at the docstring, tests and usage of the functions.

    - The original example code:
     ```python
     def concat(x, y):
         return str(x) + str(y)
     ```
    - After adding type annotation:
     ```python
     def concat(x: int, y: int) -> str:
         return str(x) + str(y)
     ```

4.  You may get errors when **Mypy is not able to infer the type of a variable**, then you must specify the type of the variable as demonstrated below.

    - The original code example:
     ```python
     d = {
       ‘a’: 1,
       ‘b’: 2,
       ‘c’: 3
     }
     ```
    - After adding type annotation:
     ```python
     d: Dict[str, int] = {
       ‘a’: 1,
       ‘b’: 2,
       ‘c’: 3
     }
     ```

5.  **To understand what different error codes mean** take a look at different [Error Codes](https://mypy.readthedocs.io/en/latest/error_code_list.html) in MyPy docs.

    - First try to find the reason behind that error. If that error can be resolved by some improvements in the codebase, then make the necessary changes.
    - If there are no options left to resolve that error, then only go for ignoring the error. **For any kind ignore** other than `[no-untyped-call]`, make sure you have a proper reason and add an explanatory comment for it - [Example 1](https://github.com/oppia/oppia/blob/b0c6ffb917663fb6482022d0f607377f7e1ee3d0/core/platform/cache/redis_cache_services.py#L61), [Example 2](https://github.com/oppia/oppia/blob/b0c6ffb917663fb6482022d0f607377f7e1ee3d0/core/controllers/oppia_root.py#L31-L33).
    - Some ignored errors can be fixed in future, so make a TODO issue for them with clear explanation like [this](https://github.com/oppia/oppia/issues/13059) and write a TODO in the file with the issue number of the issue created.


6.  When the main code file has no errors, start type annotating its corresponding test file. Note that in the test file, there may be **cases where we deliberately provide wrong (or wrongly typed) arguments to test** that the function fail on them. Such errors must be silenced using `# type: ignore[<error-code>]` where <error-code> is the code of the error to be silenced with an explanatory comment.
    - Example of such error code is `[arg-type]`. All cases of [arg-type] ignores should be explained and a TODO for the [issue](https://github.com/oppia/oppia/issues/13528) should be added above such ignores so that this test can be removed if it is unnecessary like [here](https://github.com/oppia/oppia/blob/f7a5746a80730753b32b555306f20c55d4023822/core/storage/email/gae_models_test.py#L164-L166).

7.  When you are done with **fully** adding type annotations to the files, make sure to **remove them from the mypy denylist** as told before. Also run the mypy type checks again on the entire codebase to ensure there are no more type errors.

For more information on adding types, refer to [Mypy Cheat Sheet(Python 3)](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html).

## Special Cases
1. Description: Code using `inspect.getargspec` method is throwing an error `ValueError: Function has keyword-only parameters or annotations, use getfullargspec() API which can support them` after adding type annotation.
    - Explanation: `getargspec` has been [deprecated](https://docs.python.org/3/library/inspect.html#inspect.getargspec) and does not support parsing annotations
    - Solution: Use the updated version of the method - `getfullagrspec` - this supports parsing of type annotations. [Example](https://github.com/oppia/oppia/blob/b0c6ffb917663fb6482022d0f607377f7e1ee3d0/schema_utils_test.py#L280).

## Some Important Points Before You Start
1. Use `str` instead of Text wherever applicable. (Text was used in the Python2 version of codebase. We also have a lint check now to prevent usage of Text in type annotations)
2. Types (like Dict, Any, Union etc) from the typing module can be imported in the same line. Do not use `isort:ignore`. If the import exceeds line length limit, use parenthesis to span across multiple lines. See the following cases to understand.
    ```python
    # Wrong usage
    from typing Any
    from typing import Dict

    # Correct usage (1)
    from typing import Any, Dict
    # Correct Usage (2)
    from typing import (
        Any, Callable, Dict, Iterable, Iterator, List, Optional, Sequence,
        Type, TypeVar, Tuple, Union)

    ```
3. Always annotate constants with either `Final` keyword or `Literal` keyword from typing module.
    - Use Final keyword only when you are sure that the constant is always used as a read value and should not be assigned any other value in codebase. For example you can consider the following case take from [codebase](https://github.com/oppia/oppia/blob/8d4efdb2b1521eb6432ddc12e7bed55c8e90db06/core/domain/email_subscription_services_test.py#L44)
    ```
    USER_NAME: Final = 'user'
    ```
    - Use Literal when your are sure that the constant is assigned with some initially value but at some point in the codebase constant is re-assinged. Also, Literal always ask for the initial value of constant which you have to provide using square brackets`[]`. For example Literal can be used as follows:
    ```
    NEW_VARIABLE: LITERAL['some text'] = 'some text'
4. `Literal`(s) can also be used to define a really strict type. For example if an argument of a function is annotated as `Literal['user name']` then we can only provide `user name` string to that argument. If we provide any other string then MyPy thows an argument-type error. For example function `DoFn` can only accept `user name` string not any other string. 
    ```
    def DoFn(x: Literal['user name']) -> Literal['user name']:
    return x
    ```
    Also, Literal can accept any type of value. For example:
    ```
    BOOL_VARIABLE: Literal[True]     # Means BOOL_VARIABLE is arg of True type not bool.
    JUST_SOME_STRING: Literal[9090]  # Means JUST_SOME_STRING is arg of 9090 type not int.
5. Always try to **Avoid using `Any` type, cast function and python's object keyword**. Always try to reason out why it is needed, try to arrive at a stricter type. In case you go ahead with any of the above mentioned approach, make sure you have a proper reason and add an explanatory comment for it. [Example 1](https://github.com/oppia/oppia/blob/b0c6ffb917663fb6482022d0f607377f7e1ee3d0/constants.py#L31-L33), [Example 2](https://github.com/oppia/oppia/blob/develop/core/controllers/access_validators.py#L40-L42).
6. Always try to minimize the use of Type variables, Type variable should only be used when you are sure that the same type is either used in other files or the type is very long or complex and used approx more than 4 places. You can take a look at the example taken from the [codebase](https://github.com/oppia/oppia/blob/8d4efdb2b1521eb6432ddc12e7bed55c8e90db06/core/jobs/types/model_property.py#L39).
    ```
    PropertyType = Union[
        datastore_services.Property,
        Callable[[base_models.BaseModel], str]
    ]
    ```
7. While annotating `*args` and `**kwargs` please don't use explicit sequencing types( examples: List, Tuple, Set ) unless it is required. Because MyPy consider `*args` as `Tuple` by default and `**kwargs` as `Dict[str, \<specified type>]`. For example:
    ```
    *args: str                      # is considered as Tuple[str, ...]
    *args: Tuple[str]               # is considered as Tuple[Tuple[str], ...]
    ```
    ```
    **kwargs: str                   # is considered as Dict[str, str]
    **kwargs: int                   # is considered as Dict[str, int]
    **Kwargs: Dict[str, str]        # is considered as Dict[str, Dict[str, str]]
    ```
## Adding Types For External Libraries

1. For external libraries we obtain the type information from the type stubs defined in the [typeshed](https://github.com/python/typeshed) package (which come bundled with mypy for it's current version `0.812` that we use).
    - In case of **missing stubs** (when typeshed doesn't support a library yet), mypy will throw errors and ask you to use type `Any` or type ignores to silence those errors, but this can lead to loose and inconsistent typing for imports from those packages, so we avoid that practice.
    - Instead, to overcome that, we follow the practice of **defining the stubs ourselves** only for the part of the library we are using, and place those stubs inside the `stubs/` folder. You can look at the existing stubs as an example to understand how this works.
2. Steps that are recommended while adding stubs for a library:
    - Firstly always check if there is any typing documentation already exist or not for that library, because that might be very useful while adding type annotations inside the stubs.
    - Type info files are always started with `.pyi` extension not `.py`, if you initialize a type info file with `.py` then that will not work and MyPy also not throw any error because MyPy consider that file as a normal python file.
    - Note: while defining the stubs for a function/class you should follow the same order as if a function/class defined in the main library. Taking an example of `class Pipeline`, In redis library this Pipeline class is defined in client module. So, the stubs of `Pipeline` class should also be define in client.pyi.
    ```
        redis(folder)
        |
        |->__init__.pyi
        |
        |-> core.pyi
        |
        \-> client.pyi          
    ```
## Cases Encountered in Oppia Codebase:

The following list illustrates some common MyPy typing issues encountered in the Oppia codebase and explains how to update the code in each case, in order to support strict MyPy typing for python.

### [error-1]:
Need type annotation for '`Variable_name`' (hint: "`Variable_name`: Dict[\<type>, \<type>] = ...")  [var-annotated]

##### Violation:
The MyPy is unable fetch a variable's type and that variable is not a constant but the variable is used in the codebase.

Example taken from the [codebase](https://github.com/oppia/oppia/blob/8d4efdb2b1521eb6432ddc12e7bed55c8e90db06/core/domain/action_registry.py#L41):
```
_actions = {}
```
##### Solution:

Annotate the variable properly by using test cases( or functions ) in which this variable is used.
```
_actions: Dict[str, base.BaseLearnerActionSpec] = {}
``` 

### [error-2]:
Module has no attribute "`<attribute_name>`"  [attr-defined]
##### Violation:
MyPy is not able to find attribute which is defined in a module.
##### Solution:
Sometimes in oppia codebase a module is imported indirectly into the file. Example taken from the [codebase](https://github.com/oppia/oppia/blob/8d4efdb2b1521eb6432ddc12e7bed55c8e90db06/core/domain/action_registry.py#L34)

Here, module is imported using a function `import_models()`. So, MyPy is not able to recognize that Stats_model is a simple variable or a module.

```
(stats_models,) = models.Registry.import_models([models.NAMES.statistics])
```

To fix this issue we can add an direct import for this module, but we have to import it under a condition so that it will be inert during runtime. 

```
MYPY = False
if MYPY: # pragma: no cover
    from mypy_imports import stats_models

(stats_models,) = models.Registry.import_models([models.NAMES.statistics])

```

Basically here we are importing `stats_models` module but that module is imported only during typing checking because of `if MYPY:` clause.

### [error-3]:
...
##### Violation:
...
##### Solution:
...
## Troubleshooting
1. If you are seeing type errors for unchanged files, especially which are not part of the Oppia codebase, a possible reason could be that you have the virtual environment directory inside the Oppia root folder. Moving the environment folder out of the Oppia root directory resolves this error.
