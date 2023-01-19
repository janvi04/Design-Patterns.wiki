### Introduction

The Flajolet–Martin algorithm efficiently approximates the number of distinct elements in a stream.


### Problem Statement
Finding the number of distinct elements in a data stream with repeated elements.

But why do we need distinct elements?

It has a major application in database query optimizations.
Suppose, we want to get the intersection of two collections of data. There can be different ways to do this:
1. Sort A, search each element of B in A, and retain it if it appears in A;
2. sort A, sort B, then perform a merge-like operation to determine the intersection;
3. eliminate duplicates in A and/or B using hashing or hash filters, then perform Algorithm 1 or 2.  

These strategies have cost and the sizes of the records, and the number of distinct elements plays a major role in the cost.




