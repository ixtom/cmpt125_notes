
**O-notation**, also known as **asymptotic notation**, or **order notation**, is a mathematical tool that is useful when discussing [[algorithm]] performance. It is commonly used both in the theoretical analysis of [[algorithm|algorithms]], and in practical programming for estimating running-times.
## Algorithms and Input
To analyze [[algorithm|algorithms]] mathematically, we make a number of simplifying assumptions. We assume that an [[algorithm]] $A$ takes an input of size $n$. Typically, this is an array or vector or string, with $n$ elements. We assume $A$ runs in a *finite* amount of time, i.e. it eventually stops and returns a result.
## Measuring Running Time
We are interested in how quickly [[algorithm|algorithms]] run, and so you might think that we would use real time --- such as seconds or microseconds --- to measure algorithm performance. While we do that sometimes in practice, the problem with measuring algorithm performance in real time is that it requires that we take the speed of the algorithm *and* the computer into account. Consider this example, where algorithms A and B both solve the same problem (such as sorting an array):

- Algorithm A runs in 1 second on computer C1
- Algorithm B runs in 10 seconds on computer C2

We *cannot* conclude from this alone that algorithm A is faster than algorithm B. The problem is that it might be the case that computer C1 is very fast while computer C2 is very slow. Maybe computer C2 has more programs running, or has fewer CPUs, and so had to spend time doing other things while running algorithm B.

> **Intuition**: Suppose it takes 45 minutes for a Honda to drive from SFU to UBC, while the same trip done by a Tesla takes 60 minutes. Does that mean a Honda is faster than a Tesla? Not necessarily. Maybe the Tesla was slower because of traffic or construction detours, or the driver stopped at McDonald's half way.

We should also be clear if we are talking about the **best case**, **average case**, or **worst case** running time. For example, consider how many comparisons linear search does for a value $x$ on an array of $n$ items:

- **Best case**: 1 comparison (when $x$ is the first element)
- **Average case**: about $\frac{n}{2}$ comparisons (assuming random data)
- **Worst case**: $n$ comparisons (when $x$ is the last element, or not in the array at all)

> **Advice**: It's wise to assume the worst case: if your code works well in the worst case, it will work even better in the other cases.
## Key Operations
To simplify things, computer scientists typically estimate an [[algorithm]]'s running time by measuring how much *work* it does. And this work is typically approximated by *counting* how many times it executes a some [[key operation]] of interest. A [[key operation]] is typically the most frequently executed instruction in an [[algorithm]], or the one that has the most impact on its running. This is independent of hardware and software details, and it can be applied to [[algorithm|algorithms]] written in [[pseudocode]] on paper.

We will refer to the [[key operation]] count in an [[algorithm]] as its **running time**. Keep in mind that even though we call this *time*, it is not actual time --- it is just a *count* of how many times the key instruction is executed.

It's very important to choose a sensible [[key operation]] that reflects the work the algorithm does. It should give us a pretty good estimate of the algorithms running time. For example, in [[linear search]] , there are a couple of reasonable choices for the [[key operation]]:

- Item comparison using `==`.
- Item accesses, e.g. accessing an array with `a[i]`
  of an array or vector.
- Variable assignments using `=`.

A *bad* choice of [[key operation]] would be, say, how many times `return` is called: no matter the size of $n$, [[linear search]]  only calls `return` once.

Traditionally, item **comparisons**, i.e. calls to $=$ or $\leq$, are the [[key operation]] for sorting and searching algorithms.

Be careful when comparing the running times of [[algorithm|algorithms]] with *different* [[key operation]]|. For example, comparing two strings may can take longer than comparing two integers, and so 1000 string comparisons usually takes longer than 1000 integer comparisons. 

> **Intuition** If you have $1000 Canadian and $1000 American, it's wrong to say that you have $2000 in total.
## O-Notation
When talking about algorithm running time, we are usually interested in the run time when the input to the algorithm, $n$, is big. When $n$ is small, the run time is often fast enough that we are not concerned with it.

[[O-notation]] (also known as **big O-notation**, **order notation**, or **asymptotic notation**) is a mathematical way to approximate expressions when $n$ is big.

For example, consider these two expressions:
- $n^2$
- $\frac{1}{4}n^2 - \frac{1}{4}n$

When graphed they look like this:

![[Pasted image 20260321214406.png|250]]

The key intuition is that, when $n$ is big, the shapes of these graphs look the same: they are both quadratic curves. [[O-notation]] is a mathematical notation that captures this idea in a formal way. While $\frac{1}{4}n^2 - \frac{1}{4}n$ is always less than $n^2$, in practice it is often only the fact that they both have a high-order term of $n^2$ that matters most.

Intuitively, [[O-notation]] says that the "order of magnitude" of a mathematical expression is its biggest term., i.e. its highest order term Constants and low-order terms can be ignored. For example:

- $2n$ is $O(n)$ because its high-order term is $n$
- $25n^7 -4n^3 + 20$ is $O(n^7)$ because its high-order term is $n^7$

It's easy to determine the high-order term of polynomials. For example:

- these are all $O(n)$: $n$, $n-10$, $500n + 200$, ...
- these are all $O(n^2)$: $n^2$, $n^2+100$, $n^2-100$, $2n^2+n$, $\frac{1}{2}n^2 - 500n + 700$, ...

If an [[algorithm]] runs in $O(n)$ time, then that means the [[key operation]] count can be described by some expression of the form $an+b$, where $a$ and $b$ are constants whose values we don't know.

Similarly, an algorithm that is $O(n^2)$ does $an^2 + bn + c$ [[key operation|key operations]], where $a$, $b$, and $c$ are constants that we don't know.
### O(1) Algorithms
Sometimes we say that an algorithm runs in $O(1)$ time, by which we mean its running time is some constant value independent of the size of the input. For example:
- Getting the last value of a vector takes the same amount of time no matter how big or small the vector is, and so we say it is $O(1)$.
- Pushing an item on top of a [[stack data structure|stack]] is $O(1)$ no matter the size of the stack.

Mathematically, if $a$ is a constant value that does not depend on $n$ (the size of the algorithm's input), then $a$ is $O(1)$. In other words, an $O(1)$ algorithm could take *any* amount of time, and we can't say what time is given just that it's $O(1)$. All that $O(1)$ tells us for sure is that it takes some constant amount of time that doesn't depend on the input size.
### Expression Tightness
The expression $45n - 80$ is both $O(n)$ and $O(n^3)$. When written as $45n - 80$ it is $O(n)$ because the high-order term is $n$. But if we write it as $0\cdot n^2 + 45n - 80$ then its high-order term is $n^2$. 

So we will say that $O(n)$ is **tighter** than $O(n^3)$. In practice, we want the *tightest* O-notation description for an expression since saying something like "$2n$ is $O(n^{3})$" is true but unhelpful.
### Definition of O-notation
Here is a more precise definition of O-notation:

> **Definition of O-notation.** [[Algorithm]] $A$ is order $f(n)$, written $O(f(n))$, if there exist fixed constants $k$ and $n_0$ such that $A$ requires no more than $kf(n)$ key operations to process an input of size $n \geq n_0$.

Using this definition, we can rigorously prove all the basic facts about [[O-notation]]. We won't cover these proofs in this course.
### O-notation Applied to Algorithms
| O-expression  | Name         | Example                   |
| ------------- | ------------ | ------------------------- |
| $O(1)$        | constant     | $1, 10, 34, 3538, \ldots$ |
| $O(\log n)$   | logarithmic  | $8\,\log_2 n + 5$         |
| $O(n)$        | linear       | $29n+5, n-9000$           |
| $O(n \log n)$ | linearithmic | $n\,\log_3 n + 23n - 4$   |
| $O(n^2)$      | quadratic    | $7n^2 - 4n + 22$          |
| $O(n^3)$      | cubic        | $n^3 + 2n^2 + 22n + 1$    |
| $O(2^n)$      | exponential  | $3^n + n^4 - 2n^2 + 80$   |

We use the O-notation categories in the above table to describe the running times of algorithms. For example:

- Finding the minimum value in an *unordered* vector of $n$ elements using the standard algorithm takes $n-1$ comparisons, and $n-1$ is in $O(n)$. So we say that the standard min-finding algorithm does $O(n)$ comparisons, or just that it is $O(n)$.
- Finding the minimum value in a *sorted* vector is easy: it is the first element of  the list. No matter how big $n$ is, returning the first element takes a fixed amount of work. So it always does $O(1)$ work, i.e. it is a *constant  time* algorithm whose performance doesn't depend on $n$.
- [[linear search]] does $O(n)$ comparisons in the average/worst case, and so we say it is a **linear**-time [[algorithm]]. In the best case, linear search does only 1 comparison, and so in that case, it is $O(1)$, i.e. constant time.
- [[Insertion sort]] does $O(n^2)$ comparisons in the worst-case and average-case, and so it is a **quadratic**-time [[algorithm]]. In the best case (e.g. when the data is already sorted), [[insertion sort]] only does $O(n)$ comparisons, and so it is linear, i.e. $O(n)$ in that case. 
- [[Quicksort]]  does $O(n \log n)$ comparisons in the average case, but degrades to $O(n^2)$ in the worst case. The worst-case occurs very rarely, and so many programmers --- perhaps unwisely --- treat it as if it did $O(n\log n)$ comparisons in all cases.
 - Another important sorting algorithm is [[mergesort]] is also $O(n \log n)$ comparisons in *all* cases, even the worst case. However, compared to [[quicksort]], [[mergesort]] uses about twice as much memory, and is usually a little slower on average.
- [[Binary search]] does $O(\log\,n)$ comparisons in the worst-case and average-case (in the best case it does only 1 comparison). Thus it is a **logarithmic** [[algorithm]]. This is not quite as good as $O(1)$, but in practice logarithmic algorithms are often extremely fast.

  > **Note** The base of a logarithm doesn't matter when we describe it with O-notation: $\log_a x$ and $\log_b x$ differ only by a constant factor, and so they are both $O(\log n)$.
### Two or More Algorithms in a Row
Suppose you sort a vector $n$ elements using [[insertion sort]], and then do a [[binary search]] on it for some value:

1. Sort the data using [[insertion sort]], $O(n^2)$ running time
2. Search the data using [[binary search]], $O(\log n)$ running time

In total, the sequence of these two steps has $O(n^2) + O(\log n)$ running time. The high-order term is $n^2$, and so the overall running time is $O(n^2)$.

Similarly, suppose we do linear search 3 times in a row:

1. Do linear search, $O(n)$ running time
2. Do linear search, $O(n)$ running time
3. Do linear search, $O(n)$ running time

The overall running time is $O(n) + O(n) + O(n)$, which has a high-order term of $n$. So the overall running time is $O(n)$.

In general, when we run two or more [[algorithm|algorithms]] in a row one after the other, the total running-time equals the running time of the [[algorithm]] with the highest-order running time.

> **Intuition**: From the point of view of [[O-notation]], a sequence of algorithms is only as fast as its slowest algorithm. Like how a chain is only as strong as its weakest link.
### Estimating Run-time with O-notation
If you know just the [[O-notation]] running time of an algorithm you might be able to estimate it's running time.

For example, suppose we are using a very slow computer and it takes the min-finding algorithm 1.5s to find the min of 10,000 items. How long would you expect it to take to find the min of 20,000 items, twice as much data? Since finding the min takes $O(n)$ time, the running time is linearly proportional to the size of the input. Doubling the number of items doubles the time. To find the min of 20,000 items we'd expect it to take $2 \times 1.5 = 3s$.

Now consider [[insertion sort]]. If it takes 1.5s to sort 10,000 items, how long will it take to sort 20,000 items? [[insertion sort|Insertion sort]] has $O(n^2)$ running time, meaning its time is proportional to the *square* of the size of its input. So id you increase the input size by a factor of 2, that means the running time increase by the *square* of that 2, i.e. 4 times as much time. So sorting 20,000 items is expected to take $4 \times 1.5 = 6s$.

Think about it in general. Suppose algorithm $A$ is $O(n^2)$, it takes, say, 5s to process $n$ items. How long will it take to process $2n$ items? $O(n^2)$ says that to get the running time you *square* the size of the input. The input size is $2n$, and squaring that gives $(2n)^2=2^2n^2 = 4n^2$: 4 times as the time it takes to process $n$ items. So it would take $4 \times 5 = 20s$ to process twice as many items.

The reasoning is the same for algorithms that are $O(n)$. Suppose algorithm $B$ runs in $O(n)$ time. This tells us $B$ takes about $n$ time to process $n$ items. To process twice as many items, we replace $n$ with $2n$, and so it takes twice as long.

One last example. The [basic iterative algorithm](https://en.wikipedia.org/wiki/Matrix_multiplication_algorithm) for multiplying two $n\times n$ matrices is $O(n^3)$. To multiply two $2n \times 2n$ matrices you would expect it to take $(2n)^3 = 2^3n^3 = 8n^3$, time i.e. *eight* times as long as multiplying $n \times n$ matrices.

 > **Aside**: Multiplying matrices is an important problem, e.g. it is at the core of AI learning algorithms. In the late 1960s, [Volker Strassen](https://en.wikipedia.org/wiki/Strassen_algorithm) found a matrix multiplication algorithm that takes, at worst, $O(n^{2.8})$ time. As of 2026, the [matrix multiplication algorithm with the best running time](https://en.wikipedia.org/wiki/Computational_complexity_of_matrix_multiplication) in terms of [[O-notation]] is $O(n^{2.371339})$.
## Questions
1. Besides run-time performance, what are three other kinds of questions that computer scientists may be interested in asking about an [[algorithm]]?
2. When analyzing [[algorithm|algorithms]], why do we usually write them in [[pseudocode]] instead of an actual programming language?
3. What are three reasons why it can be difficult to measure the real-time performance of an [[algorithm]]?
4. What is a [[key operation]]?
5. What is the usual [[key operation]] for searching and sorting algorithms?
6. Give an example of an [[algorithm]] whose [[key operation]] is addition.
7. What are the three main running-time cases in [[algorithm]] analysis? Which is usually the *least* important in practice?
8. Why is it often difficult to compare the running-times of [[algorithm|algorithms]] that have different [[key operation|key operations]]?
9. Write the simplest and tightest O-notation expression for each of the following:

   1. 25
   2. $n - 100$
   3. $500n + 3000$
   4. $4n^2 - 8000n - 5000$
   5. $n^2 + 1$
   6. $n^3 + n^2 + n + 1$
   7. $n^4 - 5000n^3 + 20n^2 + \log_4\,n - 143$
   8. $2^{n} + n^{10} - 25n^2$

10. For each of the following, name, or briefly describe, an [[algorithm]] that has the given performance characteristics; give a different [[algorithm]] for each question:
     1. $O(1)$ in its worst case
     2. $O(1)$ in its best case, but $O(n)$ in its worst case
     3. $O(n \log\,n)$ in the average case, but $O(n^2)$ in its worst case
     4. $O(n^2)$ in all cases (best, average, and worst)
     5. $O(n \log n)$ in its best case
     6. $O(2^n)$ in its worst case

11. Name two different sorting [[algorithm|algorithms]] that do $O(n \log\,n)$ comparisons in the average case.
12. Suppose `f(n)` has a worst-case running time of $O(n^2)$, and `g(n)` has a worst case running time of $O(500n+2000)$. What is the tightest O-expression that describes the worst-case running time of calling `f(n)` and then `f(n)`?

[[O-notation practice question solutions]].
