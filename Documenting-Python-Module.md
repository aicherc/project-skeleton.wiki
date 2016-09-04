## Docstring Style Guide
Documentation Strings (docstrings) should follow `numpy`/`scipy` style ([link](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt#common-rest-concepts)).

The sections of a docstring for a function are:
* Short Summary: a one-line summary
* Extended Summary: a few sentences to clarify _functionality_
* Parameters: a description of the function arguments
* Returns/Yields: a description of the function outputs
* See Also: a list of related functions
* Notes: a few sentences to clarify implementation details
* Examples: a few short examples of how to use the function

The sections of a docstring for a class is similar.
Instead of a `Returns/Yield` section, a class should have an `Attributes` section to describe the non-method attributes of the class.
The class may also have a `Methods` section, highlighting its most important methods.

Note that docstrings follow the Rich Structured Text (rst) formatting (e.g. `:math:` for math).




### Example Function
Below is an example from [numpy](https://github.com/numpy/numpy/blob/master/doc/example.py) of documentation for a function. Not all sections are necessary.
```python
def foo(var1, var2, long_var_name='hi'):
    """A one-line summary that does not use variable names or the
    function name.

    Several sentences providing an extended description. Refer to
    variables using back-ticks, e.g. `var`.

    Parameters
    ----------
    var1 : array_like
        Array_like means all those objects -- lists, nested lists, etc. --
        that can be converted to an array.  We can also refer to
        variables like `var1`.
    var2 : int
        The type above can either refer to an actual Python type
        (e.g. ``int``), or describe the type of the variable in more
        detail, e.g. ``(N,) ndarray`` or ``array_like``.
    long_var_name : {'hi', 'ho'}, optional
        Choices in brackets, default first when optional.

    Returns
    -------
    type
        Explanation of anonymous return value of type ``type``.
    describe : type
        Explanation of return value named `describe`.
    out : type
        Explanation of `out`.

    Other Parameters
    ----------------
    only_seldom_used_keywords : type
        Explanation
    common_parameters_listed_above : type
        Explanation

    Raises
    ------
    BadException
        Because you shouldn't have done that.

    See Also
    --------
    otherfunc : relationship (optional)
    newfunc : Relationship (optional), which could be fairly long, in which
              case the line wraps here.
    thirdfunc, fourthfunc, fifthfunc

    Notes
    -----
    Notes about the implementation algorithm (if needed).
    This can have multiple paragraphs.
    You may include some math:
    .. math:: X(e^{j\omega } ) = x(n)e^{ - j\omega n}
    And even use a greek symbol like :math:`omega` inline.

    References
    ----------
    Cite the relevant literature, e.g. [1]_.  You may also cite these
    references in the notes section above.
    .. [1] O. McNoleg, "The integration of GIS, remote sensing,
       expert systems and adaptive co-kriging for environmental habitat
       modelling of the Highland Haggis using object-oriented, fuzzy-logic
       and neural-network techniques," Computers & Geosciences, vol. 22,
       pp. 585-588, 1996.

    Examples
    --------
    These are written in doctest format, and should illustrate how to
    use the function.
    >>> a = [1, 2, 3]
    >>> print [x + 3 for x in a]
    [4, 5, 6]
    >>> print "a\n\nb"
    a
    b
    """

    pass
``` 

### Example Class
Below is an example docstring for a python class based on the guidelines [here](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt#class-docstring)
``` python
class FooBar(object):
    """ Doc String for FooBar Class.
    
    An extended summary about the `FooBar` class.

    Parameters
    ----------
    var1 : int
        One of the arguments to `FooBar.__init__()` 
    var2 : string, optional
        An optional argument when constructing `FooBar`

    Attributes
    ----------
    attr1 : int
        One of the attributes of `FooBar`

    Methods
    -------
    fizz(fizz_arg)
        A method of `FooBar`
    """
    def __init__(self, var1, var2=None):
        # __init__'s docstring is covered by the class docstring 
        self.attr1 = var1
        return

    def fizz(self, fizz_arg):
    """ fizz docstring """
        pass
    
```


## Auto-Doc Generation with `sphinx`
To explore
