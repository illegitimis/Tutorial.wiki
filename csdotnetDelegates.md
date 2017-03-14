# Delegates

## 1. Framework
`public delegate bool Predicate<in T>(T obj);`

The angle brackets indicate that this is a generic type with a single _contravariant_ type argument T, and the
method signature has a single parameter of that type. You can use the new keyword to create a delegate, it needs a method with a bool return type.

`public delegate void Action<in T1, in T2 >(T1 arg1, T2 arg2);`

`public delegate TResult Func<in T1, in T2, out TResult>(T1 arg1, T2 arg2);`


## 2. Construction
It’s only necessary in cases where the compiler cannot infer the delegate type. 

### Implicit delegate construction
When code refers to a method by name like this, the name is technically called a method group, because multiple overloads may exist for a single name.
`Predicate<int> p = IsGreaterThanZero;`
Delegates to static methods in another class
`Predicate<int> p2 = Comparisons.IsLessThanZero;`

### Implicit instance delegate
refer to an instance method by name from a context in which that  method is in scope

    public class ThresholdComparer {
        public int Threshold { get; set; }
        public bool IsGreaterThan(int value) { return value > Threshold; }
        public Predicate<int> GetIsGreaterThanPredicate() { return IsGreaterThan; }
    }

### Explicit instance delegate
can take any expression that evaluates to an object reference, and then just append .MethodName

    var zeroThreshold = new ThresholdComparer { Threshold = 0 };
    Predicate<int> greaterThanZero = zeroThreshold.IsGreaterThan;

### CreateDelegate
do not necessarily know which method or object you will use until runtime / many overloads
There are also overloads that accept the reflection API’s MethodInfo object to identify the method instead of a string.

    var greaterThanZero = (Predicate<int>) Delegate.CreateDelegate(
        typeof(Predicate<int>), zeroThreshold, "IsGreaterThan");

## 3. Conversion
### Delegate conversion and contra variance
The type parameters for the function’s parameters are all contravariant.

<https://gist.github.com/illegitimis/0b352a8ea439cd0135123697575217b8>

### Illegal delegate conversion

    Predicate<string> pred = IsLongString;
    Func<string, bool> f = pred; // Will fail with compiler error

The lack of type compatibility between ‘compatible’ delegate types may seem odd, but structurally identical delegate types don’t necessarily have the same semantics.