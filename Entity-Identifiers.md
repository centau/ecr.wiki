# Entity Identifiers

Entity identifiers are essentially pointers that allow you to lookup data.

The only criteria entity identifiers need to meet is that they must be unique.

Meeting this criteria can range from being simple to more complicated than expected.

## Simple Approach

A simple implementation would be to have registries keep track of a counter; each time a new entity is created, this counter is incremented and its value returned as the new entity's identifier. This identifier can be used to map to an internal index or used as a key directly to look up an entity's components. There would be no concern for the counter overflowing either. Numbers in Luau are represented using 64-bit floats which can represent `2^64`, i.e. `1.8446744e+19` unique values, making it very difficult (impossible?) to overflow.

## Complicated Approach

ECR uses a slightly more complicated approach.

### Reusing Indexes

The entity identifier is directly used as an array index to lookup components for a given entity. The counter approach, while simple, is not the fastest, as using the counter as an array index will result in memory growing for each entity created and using the counter as a dictionary index will result in slower lookup speeds.

Instead of a counter, ECR keeps a list of all free array indexes. When an entity is created, the first free index is chosen, removed and returned. When an entity is destroyed, its index is added to the top of the list to be reused. This makes it so component lookups for a given entity are just a single array index, and destroying and creating new entities occupy the same memory.

### Identifier Versions

However, there is an issue with this solution: since identifiers are just the internal index being used by the entity, identifiers are reused as a consequence. It may not be apparent, but this means that when a user is storing identifiers aside and using them later, they have no way of knowing if the identifier was invalidated since you saved it, i.e. the identifier was released and then a new entity was created now using the same identifier. This can easily lead to very subtle bugs.

The goal here is to reuse the internal indexes, while keeping the *overall* identifier unique.
The solution to this is to split the identifier itself into two parts:

1. The key (index).
2. The version.

The key is a number used as the internal array index for looking up components.
The version is a number that is incremented each time the key is reused to keep the overall identifier unique, giving users a method to detect if a given identifier has been invalidated or not.

In ECR, both these values are encoded in a single Luau number; the key taking 20 bits and the version taking 33 bits. 20 bits gives us a max index of 1,048,575, and 33 bits gives us a max version of 8,589,934,591. This means an ECR registry can hold up to 1,048,575 entities at any given time and that ECR can guarantee that all identifiers returned are unique until a key has been reused 8,589,934,590 times, which is good enough. In the (very rare) case that you expect the version counter to overflow, you just have to design your systems so that identifier invalidation is not an issue.

### Encoding Floats

In Luau, numbers are implemented as 64-bit floating points. The format for these floats are specified in the IEEE-754 standard. Due to how these floats work, they can perfectly represent a 53-bit integer with no rounding issues. The 53 bits are split 20 and 33 for the key and version respectively.
Extracting the lower 20 bits to get the key is as simple as a single bitwise AND operation (`bit32.band`) with a 20-bit mask which is incredibly fast.
As the `bit32` library only works with 32 bits, we must use bitshifting to write to the upper 33 bits for the version. Since we cannot actually bitshift as the upper 33 bits are out of range of the `bit32` library, we can get the same result as bitshifting by multiplying or dividing by the float a power of 2 instead.

Snippet from source code:

![image](https://user-images.githubusercontent.com/83140718/211107320-f2088258-1a7d-408f-88c6-471f89033f51.png)
