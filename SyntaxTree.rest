*class* syntaxtree.\ **SyntaxTree**

    Parser base object for designing an abstract syntax tree.

Designing
~~~~~~~~~

    The branches of the syntax tree are defined by SyntaxBranch_ objects and are attached to the main ``root``
    branch; the start/node, termination, and leaves of a branch (and root branch) are created as a
    RegularExpression -- SyntaxLeaf-factory pair.

    Leaves defined in ``globals`` (SyntaxGlobals_) apply independently of currently active branches.

    .. code-block:: python

        from re import compile

        #                     _ _ _ _ _ _ _ _
        #                    |               |
        #                    B - l - l - g - l ... E
        #                   /
        # R - l - g - l - l ... i

        ast = SyntaxTree()

        B = SyntaxBranch(node_pattern=compile("\\("), stop_pattern=compile("\\)"))
        B.adopt_self()

        B.add_leaf(compile("regex"), lambda parent, pattern, match, relstart: SyntaxLeaf(parent, match, relstart))
        ...
        ast.root.add_branch(B)
        ast.globals.add(compile("regex"), lambda parent, pattern, match, relstart: SyntaxLeaf(parent, match, relstart))

    .. code-block:: python

        from re import compile

        #                      _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
        #                    |                                  |
        #                    B1 - l - l - l - E                 |
        #                   /                                  /
        # R - l - l - l - l - l - l ... i         B3 - l - l - l - l - l - E
        #                          \\             /                 |
        #                           B2 - l - l - l ... E           |
        #                            \\ _ _ _ _ _ _ _ _ _ _ _ _ _ _ |

        ast = SyntaxTree()

        B1 = SyntaxBranch(node_pattern=compile('"'), stop_pattern=compile('"'))
        B2 = SyntaxBranch(...
        B3 = SyntaxBranch(...

        ast.root.add_branch(B1)
        ast.root.add_branch(B2)

        B2.add_branch(B3)

        B3.add_branch(B1)

        B3.add_branch(B2)

        B*.add_leaf(...
        ...

Parsing Process
~~~~~~~~~~~~~~~

    When using the special characters of regular expressions that refer to the beginning or end of a string,
    such as ``"^"`` or ``"\\Z"``, it must be noted that the row is sliced during parsing.
    The following illustration sketches the parsing process.

    .. code-block:: python

        from re import compile

        square_bracket_branch = SyntaxBranch(node_pattern=compile("\\[node]"), stop_pattern=compile("\\[end]"))
        curly_bracket_branch = SyntaxBranch(node_pattern=compile("\\{node}"), stop_pattern=compile("\\{end}"))
        square_bracket_branch.add_branch(curly_bracket_branch)

        #   node_leaf      node_leaf          end_leaf              end_leaf
        #    |    |  leafs  |    |    leafs    |   |     leafs       |   |
        #    |    \|[ - - - -|    \|{ - - - - - }|   \|- - - - - - - - ]|   |
        #    |    |         |    |             |   |                 |   |
        "... [node] foo bar {node} foo bar ... {end} ... foo bar ... [end] ..."

        ...
        "[node]"                                                    # node found
        " foo bar {node} foo bar ... {end} ... foo bar ... [end]"   # search for a sub-node
        "{node}"                                                    # sub-node found
        " foo bar "                                                 # applying Leave configurations to the remaining string
        " foo bar ... {end} ... foo bar ... [end]"                  # search for the end of a branch
        "{end}"                                                     # end of a branch found
        " foo bar ... "                                             # apply leave configurations to the remaining string
        ...

    Applicable leaves, branch-node leaves, and ending leaves of a branch are appended to a passed list
    (as SyntaxLeaf_ objects) during parsing; active branches are passed within a list to the parsing
    process and expanded by it should another branch occur, or truncated should a branch end.

    A ``SyntaxLeaf`` contains the matched ``re.Match`` object, the origin ``SyntaxBranch`` and the relative starting
    point in the row, since it is sliced during the pars process. The methods with ``total_*`` prefix return the
    actual position in the row.

    Also, the ``node`` attribute is not ``None`` but the beginning ``SyntaxBranch`` object if the leaf represents the
    beginning of a branch.


    The parse process is performed row by row using the methods with ``map_*`` prefix, or only a part solely to capture
    the branch bifurcations by ``branch_grow``. The methods ``map_leafs`` and ``branch_grow`` are interfaces to the
    actual methods which are realized as recursions, these underlying methods cannot be overwritten in inheritances.

Contents
~~~~~~~~

    | *@property*
    | **globals**\ () -> SyntaxGlobals

        The SyntaxGlobals_.


    | *@property*
    | **root**\ () -> SyntaxBranch

        The ``root`` - SyntaxBranch_


    **branch_growing**\ (*string*, *has_end*, *_branches_*) -> list[SyntaxBranch]

        Apply to a `string` only the SyntaxBranch_ configurations (skip parsing the leaves)
        and expand or shorten the list of `_branches_`.

        Via `has_end` it is specified whether the string has a terminating end and is processed in
        connection with the `multiline` parameterization of the ``SyntaxBranch``.

        The list of `_branches_` represents the current sequence of active ``SyntaxBranch``'s;
        if it is empty, the ``root`` is the current ``SyntaxBranch``.


    **map_globals**\ (*string*, *_out_*) -> list[SyntaxLeaf]

        Apply the leaves defined in the ``globals`` to a `string`,
        append the parsed leaves to the `_out_` list as SyntaxLeaf_ objects.



    **map_leafs**\ (*string*, *has_end*, *_branches_*, *_leaf_out_*) -> tuple[list[SyntaxBranch], list[SyntaxLeaf]]

        Apply the entire configurations of the SyntaxBranch_'s and their SyntaxLeaf_'s to a `string`.
        Append the parsed leaves to the list `_leaf_out_` and expand or shorten the list of active `_branches_`.

        Via `has_end` it is specified whether the string has a terminating end and is processed in
        connection with the `multiline` parameterization of the ``SyntaxBranch``.

        The list of `_branches_` represents the current sequence of active ``SyntaxBranch``'s;
        if it is empty, the ``root`` is the current ``SyntaxBranch``.



    **map_tree**\ (*string*, *has_end*, *_branches_*, *_leaf_out_*) -> tuple[list[SyntaxBranch], list[SyntaxLeaf]]

        Apply the entire configurations of the SyntaxBranch_'s and their SyntaxLeaf_'s to a `string`.
        Append the parsed leaves to the list `_leaf_out_` and expand or shorten the list of active `_branches_`.

        Then apply the leaves defined in ``globals`` to the `string` and append
        the parsed leaves as ``SyntaxLeaf`` objects to the `_leaf_out_` list.

        Via `has_end` it is specified whether the string has a terminating end and is processed in
        connection with the `multiline` parameterization of the ``SyntaxBranch``.

        The list of `_branches_` represents the current sequence of active ``SyntaxBranch``'s;
        if it is empty, the ``root`` is the current ``SyntaxBranch``.



    **purge_globals**\ () -> SyntaxGlobals

        Reinitialize the current SyntaxGlobals_.


    **purge_root**\ () -> SyntaxBranch

        Reinitialize the current ``root`` - SyntaxBranch_.



    **set_globals**\ (*__new_globals*) -> None

        Set the SyntaxGlobals_.


    **set_root**\ (*__new_root*) -> None

        Set the ``root`` - SyntaxBranch_.


****

:Date:              13 Dec 2022
:Version:           0.1
:Author:            Adrian Hoefflin [srccircumflex]
:Doc-Generator:     "pyiStructure-RSTGenerator" <prototype>

