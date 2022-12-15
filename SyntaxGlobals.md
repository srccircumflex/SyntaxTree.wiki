*class* syntaxtree.\ **SyntaxGlobals**

    A container for globally defined SyntaxLeaf_'s.

    The global leafs are created as RegularExpression -- SyntaxLeaf-factory pairs,
    additionally each object can be used as a label to remove definitions afterwards.

    .. code-block:: python

        from re import compile

        ast = SyntaxTree()
        ast.globals.add(compile("bar"), label=Any)
        ast.globals.add(compile("foo"), label=object())
        ...
        ast.globals.remove_by_label(Any)


Contents
~~~~~~~~


    **leafs**: tuple[tuple[Pattern | str, Callable[[SyntaxGlobals, Pattern | str, Match, int], SyntaxLeaf], Any], ...]


    **add**\ (*pattern*, *leaf=lambda parent, pattern, match, relstart: SyntaxLeaf(parent, match, relstart)*, *label=None*) -> None

        Add a SyntaxLeaf_-rule.
        To the `leaf`-factory is passed on occurrence of a match on `pattern`; the ``SyntaxGlobals`` object, the
        `pattern`, the ``re.Match`` and the relative start, the execution should return an SyntaxLeaf_.
        Additionally, each object can be used as a `label` to remove definitions afterwards.


    **mapping**\ (*string*, *relstart*, *_out_*) -> list[SyntaxLeaf]

        Apply each definition of global leaves to the `string`. Append matches as SyntaxLeaf_ objects to the
        list `_out_`.

        `relstart` specifies the start position of a substring.

        This method is executed inside the parsing methods in the SyntaxTree_.


    **remove_by_label**\ (*label*) -> None

        Remove all definitions with `label`.


    **remove_by_pattern**\ (*pattern*) -> None

        Remove all definitions with `pattern`.