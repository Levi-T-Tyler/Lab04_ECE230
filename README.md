# Lab 04 - SOP/POS and KMaps

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

    I this lab we were given a 4-input truth table, and had to make a KMap for it, then use that 
    K-map to write the equation in a simpler format then what was given. We do this by taking our KMap that we made 
    and use it view adjacent terms and group them together in sets based on the power of 2. We then took this equation that we made, then 
    implemented it in Vivado to be able to display onto our FPGA. We did this using some of the given files, and then writing the min and max terms in there simplified form for our FPGA. When we were done, we generated the bit-stream and programmed the board, which allowed us 
    to see that are LEDs were lighting up based on the appropriate input.

## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?

    K-maps have the two values of 01, 10 etc., around the edges of the grid. The grid contains all the values
    from our equation's truth table, just organized to only have a one-unit of difference between each values.
    Since there is only a one unit difference, these values can be grouped adjacent to other values that only have the one unit difference.

### Why are the names Sum of Products and Products of Sums?

    AND is like an alias for multiplication. OR is like the alias for addition. Sum of Products is similar to saying the OR of AND statements, but instead put into a grid so it can be easier understood. ( Sum of products = displaying the Minterm). While the products of sums are the maxterms.

### Open the test.v file – how are we able to check that the signals match using XOR?

    XOR returns true only when A and B or on, but different than each other ( exclusive or ). If we apply a XOR to all outputs and the output is true, then each output would be different.