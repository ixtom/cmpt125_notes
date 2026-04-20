## A Bit if History: Donald Knuth and the Art of Computer Programming
![[Donald-Ervin-Knuth.jpg]]

[Donald Knuth](https://en.wikipedia.org/wiki/Donald_Knuth) is a renowned computer scientist whose most famous work is a series of books called [The Art of Computer Programming](https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming). In 1962, he wrote a 7-book outline for it, and as of 2026 has not quite finished book 4.

In these books he gives detailed mathematical analyses of many fundamental algorithms. In Volume 1 (published in 1967), Knuth studied the problem of finding the max value among a list of numbers. While the max-finding algorithm is simple, determining its performance has unexpected depth.

## Finding the Max
The problem can be stated precisely as follows:

> **The Max of a List**: Given values $v_0, v_1, \ldots, v_{n-1}$ with $n > 0$, find $i$ such that $v_i \geq v_j$ for all $j$ in $0, 1, \ldots , n-1$. In other words, find the largest value among $v_0, v_1, \ldots, v_{n-1}$.

A few things to note:
- The definition allows for the possibility that the max occurs 2 or more times. 
- *Nothing* is assumed about the order of the elements: $v_0, v_1, \ldots, v_{n-1}$ could be in *any* order at all.
- $v_0, v_1, \ldots, v_{n-1}$ could be any type of value that can be compared with `>=`, e.g. numbers, chars, strings, or user-defined values. For simplicity, we'll usually think of them as numbers.
- Since $n > 0$, there is no max value for an empty list. In practice, trying to get the max of an empty list usually treated as an error.
## Testing
From the problem description we can make test cases for checking actual implementations. We'll use [[Table Based Testing|table based testing]] as follows. 

First, let's be precise about the signature of the function we are testing:

```cpp
// declaration of max function
int max(const vector<int>& v);
```

This is a [[declaration]] of the `max`, *not* a [[definition]] (a definition would include the implementation). From this we can see the input is a `vector<int>` and the output is an `int`.

So now we can create a struct for the test cases:

```cpp
struct Test_case
{
    string description;   // short English description
    vector<int> input;    // input vector
    int expected_output;  // correct answer for input
};
```

Then we can create a table of tests cases like this:

```cpp
vector<Test_case> all_tests = {
    {"single element", {5}, 5},
    {"two elements, in order", {5, 2}, 5},
    {"two elements, reversed", {2, 5}, 5},
    {"two elements, equal", {5, 5}, 5},
    {"three in order", {1, 2, 3}, 3},
    {"three reversed", {3, 2, 1}, 3},
    {"three in middle", {1, 3, 2}, 3},
    {"two threes a", {1, 3, 3}, 3},
    {"two threes b", {3, 1, 3}, 3},
    {"two threes c", {3, 3, 1}, 3},
    {"three threes", {3, 3, 3}, 3},
    {"seven random elements", {6, 9, 8, 0, 3, 3, 6}, 9},
};
```

Coming up with good test case takes experience, but try to pick cases that do a cover important and common cases.  Note that it's relatively easy to add and remove tests case, which is a big advantage of [[Table Based Testing|table based testing]].

With the table of test cases created, we can now write a function to execute all the test cases:

```cpp
void max_test()
{
    cout << "Calling max_test ..." << endl;
    int failed = 0;
    for (Test_case tc : all_tests)
    {
        int actual_output = max(tc.input);
        
        if (actual_output != tc.expected_output)
        {
            failed++;
            cout << "Test case FAILED: " << tc.description 
                 << endl;
            cout << "        Expected:" << tc.expected_output 
                 << endl;
            cout << "             Got: " << actual_output 
                 << endl;
        }
    } // for
    
    int n      = all_tests.size();
    int passed = n - failed;
    cout << "max_test: " << passed << "/" << n 
         << " tests passed" << endl;
}
```

## Basic Solution
The basic max-finding algorithm checks each element of the list to see if it's bigger than the values that have been checked earlier. Here's [[pseudocode]] that finds the index, $k$, of the max element:
- Step 1: $k \leftarrow 0$ ($\leftarrow$ means assignment)
- Step 2: if $v_1 \geq v_k$ then $k \leftarrow 1$
- Step 3: if $v_2 \geq v_k$ then $k \leftarrow 2$
- Step 4: if $v_3 \geq v_k$ then $k \leftarrow 3$
- ...
- Step i +1: if $v_i \geq v_k$ then $k \leftarrow i$
- ...
- Step n: if $v_{n-1} \geq v_k$ then $k \leftarrow n-1$
- Step n + 1: return $k$
This returns $k$, the index of the max value among $v_0, v_1, \ldots, v_{n-1}$, and so $v_k$ is the max value.

We can write this more compactly using a loop:

```
k = 0   # k is the index of the max value seen so far
for i = 1 to n - 1 do
   if v[i] >= v[k] then
      k = i
   end
end

# v[k] is the max value
```

Another method is to find the max value directly (instead of the index of the max val):

```
max_so_far = v[0]
for i = 1 to n - 1 do
   if v[i] >= max_so_far then
      max_so_far = v[i]
   end
end
```

## Basic Solution Performance
The performance of the max-finding algorithm is traditionally measured by counting how many *comparisons* it does. All computers, no matter how fast or slow, will do the same number of comparisons when they run this algorithm.

By inspecting the algorithm [[pseudocode]], we can see that it does exactly $n-1$ comparisons in *every* case, no matter where the max value happens to be located.

So we say the number of comparisons it does is proportional to $n$, i.e. it's *linear*. Or, in [[O-notation]], we can say this algorithm is $O(n)$.
## Can Fewer Comparisons be Done?
Is there a max-finding algorithm that can do fewer than $n-1$ comparisons?

In general, *no*. After setting $v_0$ to be the initial max value, we must check each of the remaining $n-1$ values to see which is the biggest. If skip even one of those values, that value might be the max; so at least $n-1$ comparisons are needed.

The max can be found more quickly in some special cases. For example, if $v_0, \ldots, v_{n-1}$ are in ascending sorted order, then $v_{n-1}$ is the max. But, in our statement of the problem, we explicitly said we are *not* assuming anything about the order of the elements, and so, in general, we can't assume the values are sorted.
## A C++ Implementation
The implementation of the max algorithm is fairly straightforward. Notice that we require at least one element in the vector `v`.

```cpp
// Pre-condition:
//    v.size() > 0
// Post-condition:
//    Returns an index value mi such that 0 <= mi < v.size()
//    and v[mi] >= v[i] for 0 <= i < v.size().
int index_of_max(const vector<int>& v) {
    if (v.empty()) cmpt::error("empty vector");

    int mi = 0;
	// note i starts at 1
    for(int i = 1; i < v.size(); i++) {
        if (v[i] > v[mi]) {
            mi = i;
        }
    }
    return mi;
}

int max_for(const vector<int>& v) {
    return v[index_of_max(v)];
}
```
## A Recursive Max
We can implement this max algorithm recursively using these two cases:

- **Base case**: if `v` has 1 element, return it
- **Recursive case**: otherwise, return the max of the first element and the max of the rest of `v`

In C++, we can implement it like this:

```cpp
int index_of_max_rec(const vector<int>& v, int begin) {
    if (begin >= v.size()) cmpt::error("empty vector");

    if (begin == v.size() - 1) {  // only 1 element, so return it
        return begin;
    } else {
        int mi = index_of_max_rec(v, begin + 1);  // recursive call
        if (v[mi] > v[begin]) {
            return mi;
        } else {
            return begin;
        }
    }
}

int index_of_max_rec(const vector<int>& v) {
    return index_of_max_rec(v, 0);
}

int max_rec(const vector<int> &v) {
    return v[index_of_max_rec(v)];
}
```
## A while-loop Implementation
This version uses a while-loop:
```cpp
int index_of_max_while(const vector<int>& v) {
    if (v.empty()) cmpt::error("empty vector");

    int mi = 0;
    int i = 1;
    while (i < v.size()) {
        if (v[i] > v[mi]) {
            mi = i;
        }
        i++;
    }
    return mi;
}

int max_while(const vector<int>& v) {
    return v[index_of_max_while(v)];
}
```
## Statement Counts
Above we counted how many comparisons the algorithm does, and we ignored everything else. But lets look at it more carefully and count how many times each statement of the algorithm is executed.

Assuming `v` contains `n` elements, we count how many times each statement is executed --- except for one:

```cpp
int index_of_max_while(const vector<int>& v) {
    if (v.empty()) cmpt::error("empty vector");

    int mi = 0;              // 1
    int i = 1;               // 1
    while (i < v.size()) {   // n
        if (v[i] > v[mi]) {  // n - 1
            mi = i;          // ???
        }
        i++;                 // n - 1
    }
    return mi;               // 1
}
```

Most of the counts are not too hard to figure out. But the one with the ??? is not so easy!
## Counting mi = i
How many times is `mi = i` called? Two extreme cases are easy:
- 0 times, when `v[0]` is the max
- n - 1 times, when `v` is in [[descending sorted order]]
What about on *average*? That's tricky! So lets run some experiments and count how many times `mi = i` is called. Here's some code that generates random vectors of length `n`:
```cpp
vector<int> rand_vec(int n) {
    vector<int> result(n);
    for(int i = 0; i < n; i++) {
        // rand() returns a random int
        // from 0 to RAND_MAX
        result[i] = rand();
    }
    return result;
}
```
`rand()` is from `<cmath>`, and it generates [[pseudo-random number|pseudo-random numbers]]. To make it truly unpredictable, we can set an initial seed for the based on the current time:

```cpp
// srand sets the seed for rand()
// time comes from <ctime>
srand(time(NULL));
```

If you *don't* set a seed, or use the same seed value every time, then the random numbers will be the *same* each time you run the program. Having the same random numbers each time can be helpful for debugging, but it's not what we want for this experiment.

Now this version of max adds a variable to count the number of times `mi = i` runs:

```cpp
int index_of_max_count(const vector<int>& v) {
    if (v.empty()) cmpt::error("empty vector");

    int mi = 0;
    int i = 1;
    int mi_assign_i_count = 0;
    while (i < v.size()) {
        if (v[i] > v[mi]) {
            mi = i;
            mi_assign_i_count++;
        }
        i++;
    }
    cout << "mi_assign_i_count = " 
         << mi_assign_i_count << "\n";
    return mi;
}
```
Now we can write some code for an experiment:
```cpp
void test() {
    const int n = 10;
    cout << "n = " << n << "\n";
    for(int i = 0; i < n; i++) {
        vector<int> v = rand_vec(n);
        index_of_max_count(v);
    }
}
```

Here are some results:
- n = 100: 4, 6, 3, 7, 5, 2  (mean = 4.5)
- n = 1000: 7, 4, 8, 5, 3, 10 (mean = 6.17)
- n = 10000: 8, 7, 5, 12, 12, 10 (mean = 9.0)
- n = 100000: 8, 9, 9, 13, 14, 9 (mean = 10.33)
- n = 1000000: 9, 11, 19, 14, 8, 12 (mean = 12.17)

These results are based on random data, so if you were to repeat these trials you won't get exactly the same values. But the means should be similar.

What's surprising about these numbers is how *small* they are, even with very large $n$. They suggest that for large amounts of randomly-ordered data `mi = i` is executed very few times. This is not obvious!

## An Estimate of the Correct Answer
Here's an informal argument about the average number of times `mi = i` is called on randomly ordered data. 

The chance that the 1st element is the largest of the first 1 is $\frac{1}{1}$. The chance that the 2nd element is the largest of the first 2 is $\frac{1}{2}$. The chance that the 3rd element is the largest of the first 3 is $\frac{1}{3}$. In general, the chance that the *n*th element is the largest of the first $n$ is $\frac{1}{n}$.

This means that there is a $\frac{1}{i}$ chance that element at location $i$ will call `mi = i`. Assuming these probabilities are independent, the total expected number of times `mi = i` is called is $H_n = \frac{1}{1} + \frac{1}{2} + \frac{1}{3} + \ldots + \frac{1}{n}$.  This expression is the *n*th [harmonic number](https://en.wikipedia.org/wiki/Harmonic_number). $H_n$ grows very slowly, e.g. $H_{1 \text{billion}}$ (the billionth harmonic number) is only about 21 (!).

So, if you call the max function on a vector with a billion entries, you would expect `mi = i` to be called about 21 times.

[Here is a visualization that shows the algorithm and how few times `mi = i` is called](https://tjd1234.github.io/Vibecoded-Visualizations/maxAlgorithm.html).

## Questions
1. Give a definition for the *min* of a list, in the same style as the definition for the max of a list.
2. Suppose you have a list of $n$ elements in some unknown order. About how many comparisons would you expect to do to calculate *both* the min and max item? What is the answer when written in [[O-notation]]?
3. Implement a more general version of the max function that returns the max element in the range `v[begin]` to `v[end-1]` (note that `v[end]` is *not* included!):
   ```cpp
   int max(const vector<int>& v, int begin, int end)
   ```
4. In your own words, explain the *seed* for the `rand()` random number generator. How is it set? What happens if you set it to the same value every time? How can you make different random numbers each run of a program?
5. What is $H_6$, i.e. the sixth harmonic number?
6. Suppose vector `v` has 5000 `int`s in some unknown order. What is the:
	1. minimum number of times that `mi = i` could be called? Under what conditions would that happen?
	2. maximum number of times that `mi = i` could be called? Under what conditions would that happen?
	3. average number of times that `mi = i` could be called?