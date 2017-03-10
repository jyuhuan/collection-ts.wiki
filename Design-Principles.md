## Sequences
The traits of sequences are captured by the abstract type `Seq`:

```ts
abstract class Seq<X> {
  abstract head(): X;
  abstract tail(): Seq<X>;
  abstract isEmpty(): boolean;
}
```

This corresponds with the mathematical recursive definition of sequences:

> A sequence is composed of a head and a tail, which is another sequence.

Linked lists are the most natural instances of this type. Sequences that support random access (such as an array) also conform to `Seq`. 


### Random Access Sequences

TODO:

## Maps

A map `Map<K, V>` is considered as a function `K => V` that maps keys to values. 

A map itself cannot be enumerated. One way to enumerate the key-value pairs in the map is by calling the `pairs` method, which returns an `Iterable<[K, V]>` of key-value pairs. 

## Sets

A set `Set<X>` is considered as a function `X => boolean`. 

A set itself cannot be enumerated. The elements in the set can only be enumerated by calling the `elements` method, which returns an `Iterable<X>` of elements.