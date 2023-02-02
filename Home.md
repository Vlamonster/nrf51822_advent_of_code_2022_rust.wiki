The pages in this Wiki explain the methodology behind the solutions.

# Day 01

## Part 1

Approaches Tried:

* Collect input into a String and then iter over it.
* Iterate over input as a finite state machine.
* Iterate over lines using a split iterator.
* Loop using an index for the input and manually increment it.

Out of these approaches the quickest way was to iterate over each byte once and keep track of whether we are currently
inside or outside a group.

## Part 2

We now have to keep track of 3 sums now instead of 1. The current solution uses an
array and sorts it before (possibly) inserting a new sum into it. A custom algorithm for doing this could be faster, but
since the difference between part 1 and part 2 is only around 300us this has not been done yet.

# Day 02

## Part 1

The scores are encoded through a match statement. It is possible to step through the input by 2 in order to skip the
whitespaces and newlines.

## Part 2

Only the encoded scores are changed.

# Day 03

## Part 1

The solution reduces the operation of checking whether both halves of a backpack contain an item into a simple bitwise
and operation. This is not only fast, but also scalable, which is needed for part 2. The way this is done is by
assigning every item (lower- or uppercase character) to a unique bit position in an integer. Because the nrf51822xxAC is
a 32-bit system, we rely on u32s. This does mean that we need separate integers to keep track of the lower- and
uppercase characters respectively.

Note that the split iterator is used, which as we saw earlier is slower than a finite state machine approach.

## Part 2

For the second part we just have to keep track of more variables.
