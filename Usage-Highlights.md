> 🏃 __Runnable Code__  
> Run [Highlights.ts](../blob/master/src/test/Highlights.ts) to see Collection.ts in action!

## Sequences

We will use `ArraySeq` as an example of `Seq`s. 

### Construction

Creating an `ArraySeq` is simple. Currently, two ways are supported:

```ts
const xs = ArraySeq.from('alice', 'bob', 'catherine', 'daniel', 'emilia', 'frank'); 
const ys = ArraySeq.tabulate(5, i => i * 2);
```

More construction methods (such as `fill`) will be added shortly.

### Higher-order Functions

Standard higher-order functions are supported. One important feature of Collection.ts is that nearly all higher-order transformational functions are guaranteed to be lazily evaluated, meaning that they will not be executed until the elements in the collection is queried. 

In addition, the return type of these operations will be the most specific type that supports the operation. In some collection libraries, performing a `map` on a `Seq` will result in an `Iterable`. In contrast, Collection.ts will still return `Seq`, yet maintaining the lazy evaluation property.

The following code demonstrates `map`, `filter`, `flatMap`, `fold`:

```ts
const shorterThanSix = xs.filter(s => s.length < 6);
const lengths = xs.map(s => s.length);
const letters = xs.flatMap(x => ArraySeq.from(...x.split('')));
const totalLength = lengths.foldLeft(0, (a, b) => a + b);
```

Chaining is also possible:

```ts
const ys = xs.filter(s => s.length < 6).map(s => "hello, " + s).flatMap(x => ArraySeq.from(...x.split('')));
```

### Operations Between `Seq`s

Zipping two lists:

```ts
const zipped = xs.zip(lengths);
```

In fact, this `zip` is a special case of `zipWith`, which allows an action to be done to merge the resulting pair in some way:

```ts
const zipWithed = xs.zipWith(lengths, (x, l) => `${x}(${l})`)
```

## Maps

We will use `HashMap` as an example.

### Construction

Creating a map is as easy as supplying a bunch of pairs:

```ts
const map1 = HashMap.from(
  ['alice', 5],
  ['bob', 3],
  ['cathy', 5],
  ['daniel', 6],
  ['emilia', 6],
  ['frank', 5],
  ['gina', 4],
  ['howard', 6]
);
```

### Higher-order Functions

Mapping is defined over the values, instead of over the pairs:

```ts
const map1Enlarged = map1.map(n => n * 100); 
```

The above line of code _defines_ a map that . Notice the word _defines_. This line does not _create_ a new map. It is merely a definition of a new map based on the old map. No actual computation will happen until the elements of the new map are queried.

Filtering is defined over the keys, instead of over the pairs:

```ts
const map1ShorterThanSix = map1.filterKey(s => s.length < 6);
```

### Custom Equivalence and Hashing Strategies

The `Map`s in Collection.ts also support custom types as keys, as long as the equivalence on key (a `Eq<K>` on the key type `K`) and the hashing strategy (a `Hash<K>` on the key type `K`) are provided. 

Suppose we have a class named `Person`:

```ts
class Person {
  name: string;
  age: number;
  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
  toString() { return `${this.name}(${this.age})` }
}
```

To create a map with `Person` as keys, write:

```ts
const map2 = HashMap.fromUnder(
  { eq: (a: Person, b: Person) => a.name == b.name && a.age == b.age },
  { hashCode: (p: Person) => StringHash.hashCode(p.name) + p.age * 37 },
  [new Person('alice', 1), true],
  [new Person('bob', 1), false],
  [new Person('cathy', 1), true]
)
```

Notice that Collection.ts also provides some preset hashing strategies, such as the `StringHash` in the code above. Of course, the equivalence and hashing strategies can also be explicitly defined by subclassing (i.e., `PersonEq extends Eq<Person>`, and similar for `Hash<Person>`). 

### Operations between `Map`s

We can do Cartesian product on maps too:

```ts
const cartProd = map1.cartesianProduct(map2);
```

## Sets

We will be using `HashSet` as an example.

### Construction

Creating a set is simple:

```ts
const set1 = HashSet.from('alice', 'bob', 'catherine', 'daniel', 'emilia', 'frank');
```

### Higher-order Functions

Lazy higher-order functions are provided for `Set`s as well:

```ts
const shorterThanSix = set1.filter(x => x.length < 6);
```

We will be supporting `contramap` shortly.

### Operations between `Set`s

Cartesian product:

```ts
const set2 = HashSet.from(true, false);
const cartProd = set1.cartesianProduct(set2);
```

Operations between sets (currently supported are union and intersection):

```ts
const set3 = HashSet.from('daniel', 'emilia', 'frank', 'gina', 'howard', 'ian');
const union = set1.union(set3);
const intersect = set1.intersect(set3);
```