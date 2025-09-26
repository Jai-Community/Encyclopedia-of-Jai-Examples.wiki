Fizz buzz is a group word game for children to teach them about division. Players take turns to count incrementally, replacing any number divisible by three with the word "fizz", and any number divisible by five with the word "buzz", and any number divisible by both three and five with the word "fizzbuzz". Fizz buzz has been used as an interview screening device for software engineers.

Programming Fizz Buzz using a while loop.
```
main :: () {

    i := 1;
    while i < 100 {
        if (i % 5) == 0 && (i % 3) == 0 {
            print("FizzBuzz\n");
        } else if (i % 3) == 0 {
            print("Fizz\n");
        } else if (i % 5) == 0 {
            print("Buzz\n");
        } else {
            print("%\n", i);
        }
        i += 1;
    }
}

#import "Basic";
```

Programming Fizz Buzz using a for loop.

```
main :: () {

    for i : 1..100 {
        if (i % 3) == 0 && (i % 5) == 0 {
            print("FizzBuzz\n");
        } else if (i % 3) == 0 {
            print("Fizz\n");
        } else if (i % 5) == 0 {
            print("Buzz\n");
        } else {
            print("%\n", i);
        }
    }


}

#import "Basic";
```

The output of both programs is the following:
```
1
2
Fizz
4
Buzz
Fizz
...
14
FizzBuzz
```
