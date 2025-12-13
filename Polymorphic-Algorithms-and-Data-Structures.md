# Polymorphic Bubble Sort

We can use the `$T` to indicate that a type is polymorphic. We can transform a bubble sort algorithm such that it can take in integer, string, float, and many other different kinds of types as input. We can generalize the function across many different types and avoid code duplication.

```
bubble_sort :: (array:[] $T, $comparison: (T, T) -> bool) {

    sorted := false;

    while !sorted {
        i := 0;
        j := 1;
        sorted = true;
        while j < array.count {
            if comparison(array[j], array[i]) {
                array[j], array[i] = array[i], array[j];
                sorted = false;
            }
            i += 1;
            j += 1;
        }
    }
}
```

We call the same bubble sort for both integer and float types, and do both ascending and descending sort.
```
main :: () {
    // array of integers
    array_integers := int.[1, 3, 2, 5, 4, 6, 9, 8, 7];

    // sort ascending
    bubble_sort(array_integers, (a,b) => a < b);
    print("%\n", array_integers);

    // sort descending
    bubble_sort(array_integers, (a,b) => a > b);
    print("%\n", array_integers);

    // array of floats
    array_floats := float.[1.5, 3.2, 2.1, 0.75, 4.8, 9.6, 10.9, 8.3, 7.2];

    // sort ascending
    bubble_sort(array_floats, (a,b) => a < b);
    print("%\n", array_floats);

    // sort descending
    bubble_sort(array_floats, (a,b) => a > b);
    print("%\n", array_floats);
}
```
# Polymorphic Insertion Sort

We can use the `$T` to indicate that a type is polymorphic. We can transform an insertion sort algorithm such that it can take in integer, string, float, and many other different kinds of types as input. We can generalize the function across many different types and avoid code duplication.

```
insertion_sort :: (array: [] $T, $compare: (T, T) -> bool) {
    i := 1;
    while i < array.count {
        key := array[i];
        j := i - 1;
        while j >= 0 && compare(key, array[j]) {
            array[j + 1] = array[j];
            j -= 1;
        }
        array[j + 1] = key;
        i += 1;
    }
}
```

We call the same insertion sort for both integer and float types.

```
main :: () {
    array_integers := int.[5,3,6,7,1,2];
    insertion_sort(array_integers, (a,b) => a < b);
    print("%\n", array_integers);

    array_floats := float.[3.14, 97.3, 60.3, 4.5, 1.2];
    insertion_sort(array_floats, (a,b) => a < b);
    print("%\n", array_floats);
}
```
# Polymorphic Selection Sort

We can use the `$T` to indicate that a type is polymorphic. We can transform a selection sort algorithm such that it can take in integer, string, float, and many other different kinds of types as input. We can generalize the function across many different types and avoid code duplication.
```
selection_sort :: (array: [] $T, $compare: (T, T) -> bool) {
    N := array.count - 1;
    for i : 0..N {
        ele := i;
        for j : (i+1)..N {
            if compare(array[j], array[ele]) {
                ele = j;
            }
        }
        array[ele], array[i] = array[i], array[ele];
    }

}
```
We call the same selection sort for both integer and float types.
```
main :: () {
    array_integers := int.[5,3,6,7,1,2];
    selection_sort(array_integers, (a,b) => a < b);
    print("%\n", array_integers);

    array_floats := float.[3.14, 97.3, 60.3, 4.5, 1.2];
    selection_sort(array_floats, (a,b) => a < b);
    print("%\n", array_floats);
}
```

# Polymorphic Quicksort
We can use the `$T` to indicate that a type is polymorphic. We can transform a quicksort algorithm such that it can take in integer, string, float, and many other different kinds of types as input. We can generalize the function across many different types and avoid code duplication.
```
quicksort :: (array: [] $T, $compare: (T,T) -> bool) {

    partition :: (array: [] $T, low: int, high: int, $compare: (T,T) -> bool) -> int {
        pivot := array[high];

        i := low;
        j := low;
        while j < high {
            if compare(array[j], pivot) {
                array[i], array[j] = array[j], array[i];
                i += 1;
            }
            j += 1;
        }
        array[i], array[high] = array[high], array[i];
        return i;
    }

    quicksort_helper :: (array: [] $T, low: int, high: int, $compare: (T,T) -> bool) {
        if (low >= high || low < 0) {
            return;
        }

        p := partition(array, low, high, compare);
        quicksort_helper(array, low, p - 1, compare);
        quicksort_helper(array, p + 1, high, compare);
    }

    quicksort_helper(array, 0, array.count - 1, compare);
}
```
We call the same quicksort for both integer and float types.
```
main :: () {
    array_integers := int.[5,3,6,7,1,2];
    quicksort(array_integers, (a,b) => a < b);
    print("%\n", array_integers);

    array_floats := float.[3.14, 97.3, 60.3, 4.5, 1.2];
    quicksort(array_floats, (a,b) => a < b);
    print("%\n", array_floats);
}
```