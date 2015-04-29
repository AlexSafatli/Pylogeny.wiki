The tree search space is abstracted as a graph where a number of graph algorithms and analyses can be performed on it. This utilizes the NetworkX library to help us. Accessing elements of the graph can be done by iteration or by node name, and properties of the space can be identified by function.

Exploring the space is done by [[performing rearrangements|Rearrangements]] on trees as `topology` objects where different methods of exploration include a range of enumeration and stochastic-based sampling approaches. Rearranging trees in the search space reroots resultant trees to the lexicographically lowest-order taxa name. This means that different rearrangements that lead to the same topology, with a possibly different ordering of leaves, can still be recognized as not being a new addition to the space.

A minimal example to demonstrate constructing a landscape from an alignment file, and finding trees in the space, is found below. The landscape is initialized with a single tree corresponding to an approximate maximum likelihood tree as determined using the FastTree executable.

    from pylogeny.alignment import *
    from pylogeny.landscape import landscape

    # Open an alignment compatible with the strict PHYLIP format.
    ali = phylipFriendlyAlignment('al.fasta') # found in /tests/
    startTree = ali.getApproxMLTree() # use FastTree

    # Create the landscape with a root tree.
    lscape = landscape(ali,starting_tree=startTree,root=True)

    # Explore around that tree.
    trees = lscape.exploreTree(lscape.getRoot())

Our variable `trees` now holds a list of integers. These integers correspond to the names of new trees that have been added to the landscape. These trees are neighbors to the root node of the landscape. We could investigate the first tree that has been added by using the following code.

    first = lscape.getTree(trees[0])
    print first # print its Newick string