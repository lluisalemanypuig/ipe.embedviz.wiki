# Head vectors

A head vector is a graph description consisting of a list of `n` non-negative integer numbers `a_1 a_2 ... a_n` where the `i`-th number indicates the parent (the head) of the `i`-th node. A head vector usually contains `0` elements to indicate nodes with no parent. For example, in
```
(1) head of node:   0 1 2 3 4 5 6 7 8
    index of node:  1 2 3 4 5 6 7 8 9
```
the first node has no parent (no head), the second vertex has as parent the first vertex, the third vertex's parent is the second vertex, and so on. The head vector above described as graph path of 9 vertices. By exchanging some parents with a few zeros we describe a forest. The following describes a forest of three 3-vertex graph paths:
```
(2) head of node:   0 1 2 0 4 5 0 7 8
    index of node:  1 2 3 4 5 6 7 8 9
```
If we do not use zeros, we can describe cyles. The following describes a 4-vertex cycle
```
(3) head of node:   2 3 4 1
    index of node:  1 2 3 4
```

# Edge list

Simply enough, by `Edge list` we refer to the list of pairs of connected edges in our graph. The list of edges of each of the graphs described above are:
```
(1) {1,2}, {2,3}, {3,4}, {4,5}, {5,6}, {6,7}, {7,8}, {8,9}
(2) {1,2}, {2,3},        {4,5}, {5,6},        {7,8}, {8,9}
(3) {1,2}, {2,3}, {3,4}, {4,1}
```

In this Ipelet, you can write an edge list as a sequence of integer numbers separated by an arbitrary amount of spaces, commas, and even by the character `|`. The Ipelet will get rid of those for you.

# Linear arrangement and inverse linear arrangement

Informally, a linear arrangement describes the position of each vertex of a graph along a horizontal line. In more formal words, a linear arrangement is a function that maps every vertex to a natural number. For example, with the following linear arrangement
```
vertex | position
     1 - 4
     2 - 3
     3 - 1
     4 - 2
```
we place vertex `1` at position `4`, vertex `2` at position `1`, and so on. In a horizontal line, this looks like this
```
vertex:   3 4 2 1
position: 1 2 3 4
```

The inverse linear arrangement simply acts as the opposite of a linear arrangement: it gives us, for every position, what vertex there is in that position. For the linear arrangement given above, its inverse is
```
position | vertex
       1 - 3
       2 - 4
       3 - 2
       4 - 1
```

# The Ipelet dialog

In the main dialog you will find all the relevant text boxes to input your data. Each box is labelled with the type of information you need to input in that box. However, there are constraints on how to input the data:

- You have to specify at least a head vector or an edge list,
- You cannot input both head vector and edge list,
- There is no need to specify a linear arrangement or an inverse linear arrangement: if neither is given then the identity arrangement and inverse arrangement are used,
- When both arrangement and inverse arrangement are given, one has to be the inverse of the other.

This is the dialog of the ipelet.

[[https://github.com/lluisalemanypuig/ipe.embedviz/blob/master/figures/main_dialog.png]]