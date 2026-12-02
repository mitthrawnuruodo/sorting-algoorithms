# Sorting algorithms: insertion sort, quicksort and a hybrid

## Introduction

In this lesson you will learn two classic sorting algorithms, find out how to measure which is faster, and combine them into a hybrid that beats both.

### What you will be able to do

By the end of this lesson you should be able to:

1. Explain why sorted data matters, using binary search as the example.
2. Describe, trace and implement insertion sort and quicksort.
3. State the best, average and worst case complexity of both, and explain what causes each case.
4. Time code reliably in JavaScript.
5. Build a hybrid quicksort that hands small partitions to insertion sort, benchmark it, and explain the results.

The exit quiz and self-check at the end let you test yourself against each of these.

### What you need

- Comfort with variables, loops, arrays, functions and basic recursion. Big O notation is recapped briefly.
- Node.js 18 or newer. All code is plain JavaScript as ES modules: add `{"type": "module"}` to `package.json`, or name your files `.mjs`.

### How to use this lesson

The lesson has three parts that work together:

- **This article** is the main text. Read it in order and run every code example yourself.
- **The sorting visualiser** ([open it here](https://claude.ai/artifact/TGXNdMiQREbcrkWRckiiui)) lets you step through insertion sort and quicksort one comparison at a time. Use it whenever a trace table here feels abstract. It also contains the interactive version of the exit quiz.
- **The companion video** explains the same ideas with different examples. Watch it before the article for an overview, or afterwards to see the topic from another angle.

### Try it activities: in class or on your own

The article contains short **Try it** activities. Each one has two versions:

- **In class:** think on your own for a minute, discuss with the person next to you, then share with the room (think-pair-share).
- **On your own:** predict, commit, check. Write down your prediction *before* you run anything, explain it in two sentences (saying it out loud to a rubber duck counts), and only then check the answer at the end of the article. Writing it down first matters: it stops you from peeking and fooling yourself.

Working alone and want someone to argue with? You can use an AI assistant as a sparring partner, as long as it does not do the thinking for you. Start the chat with this prompt:

> I am learning sorting algorithms. I will explain my reasoning about a problem. Do not give me the answer or write code for me. Instead, ask me one question at a time that tests whether my reasoning holds, and point out where I am vague. If I am right, say so and ask me to explain why.

## 1. Why sort?

Sorted data can be searched, merged, deduplicated and ranked much faster than unsorted data. Searching shows the difference most clearly.

### Two ways to search

**Linear search** checks every element from the start until it finds the target. On n elements it needs up to n checks: O(n).

**Binary search** looks at the middle element. If the target is larger, it throws away the left half; if smaller, the right half. Every step halves what is left, so it needs at most about log2(n) checks: O(log n). On 1,000,000 elements, that is 20 checks instead of 1,000,000.

```js
export function binarySearch(arr, target) {
  let lo = 0;
  let hi = arr.length - 1;
  while (lo <= hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1; // not found
}
```

There is a catch: binary search only works if the array is sorted. That is the reason this lesson exists.

> **Try it 1: is sorting worth it?**
>
> You have an unsorted list of 1,000,000 customer numbers. Is it worth sorting the list before searching it? Does your answer change if you search it once, or 10,000 times?
>
> *In class:* think for one minute, then compare with your neighbour. *On your own:* write your answer and a reason before checking the answers section.

### How fast is fast? A Big O refresher

Big O describes how the work grows as the input grows, ignoring constant factors. The difference between the common growth rates is enormous at real-world sizes:

| Growth | Name | Rough operations at n = 1,000,000 |
| --- | --- | --- |
| O(log n) | Logarithmic | 20 |
| O(n) | Linear | 1,000,000 |
| O(n log n) | Linearithmic | 20,000,000 |
| O(n^2) | Quadratic | 1,000,000,000,000 |

### Words to describe a sorting algorithm

You will use these four terms throughout the lesson:

- **In-place:** sorts inside the original array, needing very little extra memory.
- **Stable:** equal elements keep their original order. This matters when you sort objects: sort students by name, then stably by grade, and students with the same grade stay in name order.
- **Comparison-based:** the algorithm only ever asks "is a smaller than b?". It can be proven that no comparison sort can do better than O(n log n) on average.
- **Adaptive:** runs faster when the input is already partly sorted.

## 2. Insertion sort

Insertion sort builds a sorted section at the front of the array and inserts one new element at a time into its correct place. It is simple, slow on large random data, and surprisingly fast on small or nearly sorted data.

### The idea

Think of sorting a hand of playing cards. You pick up one card at a time and slide it left past every larger card until it sits next to a smaller one. The cards to the left of your hand are always sorted.

### Tracing it

Here is insertion sort on `[5, 2, 4, 6, 1, 3]`. The bar separates the sorted part (left) from the part not yet handled (right).

| Step | Take | Shifted right | Array after |
| --- | --- | --- | --- |
| start | | | 5 \| 2 4 6 1 3 |
| 1 | 2 | 5 | 2 5 \| 4 6 1 3 |
| 2 | 4 | 5 | 2 4 5 \| 6 1 3 |
| 3 | 6 | nothing | 2 4 5 6 \| 1 3 |
| 4 | 1 | 6, 5, 4, 2 | 1 2 4 5 6 \| 3 |
| 5 | 3 | 6, 5, 4 | 1 2 3 4 5 6 |

Look at step 3. The 6 is already in the right place, so it costs one comparison and no shifts. That is why insertion sort is **adaptive**: the more sorted the input already is, the less work it does.

Step through the same array in the visualiser (choose *Insertion sort*) and watch the counters.

### The code

```js
export function insertionSort(arr, lo = 0, hi = arr.length - 1) {
  for (let i = lo + 1; i <= hi; i++) {
    const current = arr[i];
    let j = i - 1;
    // Shift larger elements one step right to make room
    while (j >= lo && arr[j] > current) {
      arr[j + 1] = arr[j];
      j--;
    }
    arr[j + 1] = current;
  }
  return arr;
}
```

Three details worth noticing:

- It **shifts** larger elements instead of swapping. One write per step instead of three.
- The test is `arr[j] > current`, not `>=`. Equal elements are never moved past each other, which makes the sort **stable**.
- `lo` and `hi` let it sort just one slice of the array. You do not need that yet, but the hybrid in section 6 does.

### How fast is it?

| Case | When | Time |
| --- | --- | --- |
| Best | Already sorted | O(n) |
| Average | Random order | O(n^2) |
| Worst | Reverse sorted | O(n^2) |
| Extra memory | | O(1), in-place |

> **Try it 2: count the work**
>
> Add two counters to `insertionSort`: one for comparisons (`arr[j] > current`) and one for shifts. Before running anything, predict both counts for 1,000 elements that are (a) already sorted, (b) reverse sorted, (c) random. Then run it and compare.
>
> *In class:* predict on your own, agree on a prediction with your neighbour, then run it. *On your own:* write your three predictions down first, then run it, then read the answer.

## 3. Quicksort

Quicksort picks one element as a **pivot**, moves everything smaller to its left and everything else to its right, then sorts the two sides the same way. On average it needs O(n log n) time, and in practice it is one of the fastest general-purpose sorts.

Tony Hoare devised it in 1959 while studying machine translation at Moscow State University. To look words up in a dictionary stored on magnetic tape, he first needed the words of each sentence in alphabetical order. ([Computer History Museum](https://computerhistory.org/profile/sir-antony-hoare/), [Stanford](https://cs.stanford.edu/people/eroberts/courses/soco/projects/2008-09/tony-hoare/quicksort.html))

### The idea: divide and conquer

1. **Choose a pivot.** We use the middle element.
2. **Partition:** rearrange the array so all elements smaller than the pivot come before it and the rest after it. The pivot is now in its final position and never moves again.
3. **Recurse** on the left part and on the right part. A part with 0 or 1 elements is already sorted, so the recursion stops there.

### Tracing one partition

Take `[5, 2, 4, 6, 1, 3]`. The middle element is 4. First swap it to the end, out of the way: `[5, 2, 3, 6, 1, 4]`.

Now walk an index `j` through the array. A second index `i` marks the end of the "smaller than pivot" zone. Whenever `arr[j]` is smaller than the pivot, swap it into the zone and move `i` on.

| j | arr[j] | Less than 4? | Action | Array after | i |
| --- | --- | --- | --- | --- | --- |
| 0 | 5 | no | | 5 2 3 6 1 4 | 0 |
| 1 | 2 | yes | swap arr[0], arr[1] | 2 5 3 6 1 4 | 1 |
| 2 | 3 | yes | swap arr[1], arr[2] | 2 3 5 6 1 4 | 2 |
| 3 | 6 | no | | 2 3 5 6 1 4 | 2 |
| 4 | 1 | yes | swap arr[2], arr[4] | 2 3 1 6 5 4 | 3 |
| end | | | swap pivot into arr[3] | 2 3 1 **4** 5 6 | |

The 4 is now at index 3 for good. Quicksort continues with `[2, 3, 1]` and `[5, 6]`. Step through this in the visualiser (choose *Quicksort*) to see `i`, `j` and the pivot move.

### The code

This version uses the Lomuto partition scheme with the middle element as pivot:

```js
export function partition(arr, lo, hi) {
  // Use the middle element as pivot, moved to the end
  const mid = lo + Math.floor((hi - lo) / 2);
  [arr[mid], arr[hi]] = [arr[hi], arr[mid]];
  const pivot = arr[hi];

  let i = lo; // arr[lo..i-1] holds elements smaller than the pivot
  for (let j = lo; j < hi; j++) {
    if (arr[j] < pivot) {
      [arr[i], arr[j]] = [arr[j], arr[i]];
      i++;
    }
  }
  [arr[i], arr[hi]] = [arr[hi], arr[i]]; // pivot to its final place
  return i;
}

export function quickSort(arr, lo = 0, hi = arr.length - 1) {
  if (lo < hi) {
    const p = partition(arr, lo, hi);
    quickSort(arr, lo, p - 1);
    quickSort(arr, p + 1, hi);
  }
  return arr;
}
```

### Why the pivot matters

Quicksort is fast when each pivot splits its range roughly in half: about log2(n) levels of recursion, each doing O(n) work.

If the pivot is always the smallest or largest element, one side is empty and the other has everything else. Then there are n levels instead of log2(n), and the time becomes O(n^2). Many textbook versions use the last element as pivot. Give that version an already sorted array of 20,000 numbers and every pivot is the largest element. It does not just get slow: it crashes with `RangeError: Maximum call stack size exceeded`, because every level of recursion uses stack space.

Using the middle element fixes sorted and reversed input. Other common choices are a random element, or the median of the first, middle and last elements. Our version still has one weakness, though. You will discover it in the exercise.

### How fast is it?

| Case | When | Time |
| --- | --- | --- |
| Best | Every pivot splits evenly | O(n log n) |
| Average | Random input | O(n log n) |
| Worst | Every pivot is an extreme value | O(n^2) |
| Extra memory | Recursion stack | O(log n) average, O(n) worst |

Quicksort is in-place but **not stable**: the long-distance swaps can reorder equal elements. It is **not adaptive** either: sorted input brings no speed-up.

> **Try it 3: partition by hand**
>
> On paper, run one call of `partition` on `[9, 4, 7, 1, 8, 2]`. Which element is the pivot? Write down the array after each swap, and the index the function returns. Then check your answer with `console.log` or the visualiser.
>
> *In class:* do it on your own, then swap papers with your neighbour and check each other's trace. *On your own:* finish the whole trace on paper before you check anything.

## 4. Which one when?

Neither algorithm wins everywhere. Quicksort wins on large random data; insertion sort wins on small or nearly sorted data. Combining them gives you the best of both.

| | Insertion sort | Quicksort |
| --- | --- | --- |
| Average time | O(n^2) | O(n log n) |
| Worst time | O(n^2), reversed input | O(n^2), bad pivots |
| Nearly sorted input | Excellent, close to O(n) | No benefit |
| Small arrays (under about 30) | Very fast: one tight loop, no recursion | Slower: a function call for every tiny partition |
| Extra memory | O(1) | O(log n) stack, O(n) worst |
| Stable | Yes | No |
| Easy to get right | Yes | Fiddly: off-by-one errors, pivot choice, duplicates |

Real sort functions are almost always hybrids. Until 2018, V8 (the JavaScript engine in Chrome and Node) sorted arrays with a quicksort that fell back to insertion sort for short arrays and partitions of about 10 elements, which is exactly what you will build in section 6. Since V8 7.0 / Chrome 70 it has used TimSort, a stable merge sort that also uses insertion sort for short runs. ([V8 blog: Getting things sorted in V8](https://v8.dev/blog/array-sort))

## 5. Timing code in JavaScript

One stopwatch reading tells you almost nothing. To compare algorithms fairly you need a warm-up run, several timed runs on fresh copies of the same data, a check that the result is correct, and the median of the times.

### The tool

`performance.now()` returns a time in milliseconds as a decimal number, precise to a fraction of a millisecond. It is built into browsers and Node 16+. Read it before and after, and subtract:

```js
const start = performance.now();
doSomething();
const elapsed = performance.now() - start; // milliseconds
```

`console.time()` and `console.timeEnd()` are fine for a quick look, but they only print the time; you cannot calculate with it.

### Five rules for fair timing

1. **Sort a fresh copy every run.** Our sorts work in place. Run the same array twice and the second run sorts data that is already sorted. Copy with `data.slice()`, and do the copying *outside* the timed part.
2. **Give every algorithm the same data.** Generate each data set once, then hand each algorithm its own copy. Otherwise you are comparing data sets, not algorithms.
3. **Warm up first.** V8 starts by interpreting a function, and only compiles it into optimised machine code once it has run for a while (just-in-time, or JIT, compilation). The first run is often slower than the rest, so do one run you do not time.
4. **Repeat, and take the median.** Garbage collection and other programs cause random spikes. The median (the middle value once the times are sorted) ignores a single outlier, while the average does not.
5. **Check the result.** A fast sort that does not sort is worthless. Check the output after every run, outside the timed part.

### A timing helper

This helper follows all five rules. Use it as is; writing it is not the point of the lesson.

```js
// bench-utils.js
export function isSorted(arr) {
  for (let i = 1; i < arr.length; i++) {
    if (arr[i - 1] > arr[i]) return false;
  }
  return true;
}

// Returns the median time in ms of `runs` runs of sortFn on copies of data
export function timeSort(sortFn, data, runs = 5) {
  sortFn(data.slice()); // warm-up, not timed
  const times = [];
  for (let r = 0; r < runs; r++) {
    const copy = data.slice(); // copying is not timed
    const start = performance.now();
    sortFn(copy);
    const end = performance.now();
    if (!isSorted(copy)) throw new Error(`${sortFn.name} did not sort correctly`);
    times.push(end - start);
  }
  times.sort((a, b) => a - b);
  return times[Math.floor(times.length / 2)];
}
```

Notice the last two lines. Without a compare function, JavaScript's built-in sort compares numbers *as strings*: `[10, 9, 1].sort()` gives `[1, 10, 9]`. For numbers, always pass `(a, b) => a - b`.

> **Try it 4: predict the time**
>
> Use `timeSort` to time `insertionSort` on a random array of 10,000 numbers. Before you time it on 50,000 numbers, predict the result from the 10,000 result. Then run it.
>
> *In class:* everyone writes a prediction down; the closest guess in the room wins. *On your own:* write your prediction and your reasoning down, then run it.

## 6. Your turn: build and benchmark a hybrid quicksort

You will build a quicksort that hands small partitions to insertion sort, race it against the two pure algorithms on four kinds of data, and explain what you see. Expect your results to contain at least one surprise.

**You start with:** a file `sorts.js` containing `insertionSort`, `partition` and `quickSort` from sections 2 and 3, and `bench-utils.js` from section 5.

### Task 1: Build `hybridSort`

Most of quicksort's recursive calls are on tiny partitions, and every call has a cost. Below a certain size, insertion sort is faster. Complete this function in `sorts.js`:

```js
export function hybridSort(arr, lo = 0, hi = arr.length - 1, threshold = 16) {
  // 1. If the range lo..hi holds `threshold` elements or fewer,
  //    sort it with insertionSort(arr, lo, hi) and return.
  // 2. Otherwise partition, exactly as quickSort does.
  // 3. Recurse into both halves with hybridSort (pass the threshold on).
  return arr;
}
```

Check it with `isSorted` on a random array of 100,000 numbers before you time anything.

### Task 2: Benchmark the three algorithms

Create `datasets.js` with these data generators:

```js
// datasets.js
export const random = (n) =>
  Array.from({ length: n }, () => Math.floor(Math.random() * 1_000_000));
export const sorted = (n) => Array.from({ length: n }, (_, i) => i);
export const reversed = (n) => Array.from({ length: n }, (_, i) => n - i);
export function nearlySorted(n) {
  const arr = sorted(n);
  for (let k = 0; k < n / 100; k++) { // swap 1% of positions
    const i = Math.floor(Math.random() * n);
    const j = Math.floor(Math.random() * n);
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}
export const fewUnique = (n) =>
  Array.from({ length: n }, () => Math.floor(Math.random() * 10));
```

Then write `bench.js`. For each data set (random, nearly sorted, reversed, few unique), time `insertionSort`, `quickSort` and `hybridSort` with `timeSort`, and print one row per data set with `console.table`.

- **Sizes:** 10,000 and 100,000 for all three. Add 1,000,000 for quicksort and the hybrid only. Insertion sort on 1,000,000 random numbers would take hours.
- **Errors:** wrap each timing in `try...catch` and store the error message instead of a time, so one failure does not stop the whole run.
- **Reference:** also time the built-in sort: `(a) => a.sort((x, y) => x - y)`.

Before you run the benchmark, predict the winner for each data set and write it down.

### Task 3: Find the best threshold

Time `hybridSort` on the same 1,000,000-element random array with thresholds 1, 4, 8, 16, 32, 64, 128 and 256. To pass the threshold through `timeSort`, wrap the call: `(a) => hybridSort(a, 0, a.length - 1, t)`.

### Task 4: Share your results

Timing depends on the machine, so results vary between people. That variation is worth seeing.

- **In class:** add your results for 100,000 elements and your best threshold to the shared table your teacher sets up, then discuss the differences in the room.
- **On your own:** post your 100,000-element results table, your best threshold, your computer (e.g. "M1 MacBook Air, Node 22") and one thing that surprised you to the course discussion thread. Then read at least two other posts and reply to one: does their result agree with yours? If not, why not?

### Task 5: Analyse

Write a short analysis, about one paragraph per question:

1. How much faster is the hybrid than plain quicksort on random data? Why?
2. Which threshold was fastest? What happens when the threshold is too small, and when it is too large?
3. Insertion sort did well on one data set. Which one, and why?
4. Something should have crashed. Which algorithm, on which data, with which error? Explain the cause. (Hint: what does `partition` do with elements that are *equal* to the pivot?)
5. How does your fastest sort compare to the built-in sort? Suggest reasons for the difference.
6. When does 10 times more data mean about 10 times more time, and when does it mean about 100 times more?

Compare your predictions from Task 2 with what happened. Where you were wrong is where you learn the most.

### Stretch goals

- Fix the crash from question 4 with **three-way partitioning**: split the range into less than, equal to and greater than the pivot, and recurse only into the outer two parts.
- Recurse into the smaller part and loop over the larger one. This keeps the stack depth at O(log n) whatever the pivot.
- Let your sorts take a compare function, so they can sort objects, e.g. `(a, b) => a.grade - b.grade`. Is your hybrid stable? How can you test it?
- Run the benchmark in a browser as well. Chrome uses V8, like Node; Firefox uses a different engine. Do the rankings change?

## 7. Exit quiz and self-check

Eight questions, one answer each. Answer all eight before checking. The [interactive version in the visualiser](https://claude.ai/artifact/TGXNdMiQREbcrkWRckiiui#quiz) marks your answers and explains them.

**1. What must be true for binary search to work?**

- a) The array is sorted
- b) The array has no duplicates
- c) The array length is a power of two
- d) The array contains only numbers

**2. You will search an unsorted list of n elements exactly once. What is fastest?**

- a) Linear search
- b) Sort it first, then use binary search
- c) Both take about the same time
- d) Binary search on the unsorted list

**3. How long does insertion sort take on an array of n elements that is already sorted?**

- a) O(1)
- b) O(n)
- c) O(n log n)
- d) O(n^2)

**4. `partition(arr, lo, hi)` has just returned index p. What is guaranteed?**

- a) The whole range lo..hi is now sorted
- b) The pivot is at p in its final position, with only smaller elements before it
- c) The parts on each side of p have the same size
- d) The pivot was the median of the range

**5. What makes quicksort take O(n^2) time?**

- a) The array is very large
- b) The pivot is again and again the smallest or largest element in its range
- c) The array is already sorted, with the middle element as pivot
- d) Using recursion instead of a loop

**6. Which of the sorts in this lesson, as written here, is stable?**

- a) Insertion sort
- b) Quicksort
- c) Both
- d) Neither

**7. Why does `timeSort` copy the data before every timed run?**

- a) Because the sorts work in place, so a reused array would already be sorted in later runs
- b) Because copying helps the JIT compiler optimise the sort
- c) Because `performance.now()` only works on new arrays
- d) To save memory

**8. Why is the hybrid faster than plain quicksort on random data?**

- a) Insertion sort is O(n log n) on small arrays
- b) It replaces many recursive calls on tiny partitions with one fast loop
- c) It chooses better pivots
- d) It is stable

### Self-check: can you now do this?

Go through the learning outcomes. If a quiz question or Try it activity linked to an outcome went wrong, reread that section before moving on.

| Learning outcome | Quiz | Try it | Section |
| --- | --- | --- | --- |
| 1. Explain why sorted data matters | 1, 2 | 1 | 1 |
| 2. Describe, trace and implement insertion sort and quicksort | 3, 4 | 2, 3 | 2, 3 |
| 3. State and explain best, average and worst cases | 3, 5, 6 | 2 | 2, 3, 4 |
| 4. Time code reliably in JavaScript | 7 | 4 | 5 |
| 5. Build, benchmark and explain a hybrid | 8 | Tasks 1-5 | 6 |

## 8. Answers

Check these only after you have written down your own answer.

### Try it activities

**Try it 1: is sorting worth it?** For a single search, no. Linear search costs at most 1,000,000 checks, while sorting alone costs about 20,000,000 operations (n log n). For 10,000 searches, yes. Linear search would need up to 10,000 x 1,000,000 = 10,000,000,000 checks. Sorting once (about 20,000,000) plus 10,000 binary searches (10,000 x 20 = 200,000) is roughly 500 times less work.

**Try it 2: count the work.** Already sorted: 999 comparisons and 0 shifts, one comparison per element. Reverse sorted: 499,500 comparisons and 499,500 shifts, which is n(n-1)/2, because every element moves all the way to the front. Random: roughly 250,000 of each, about half the worst case, because on average each element moves halfway. Your exact random numbers will differ slightly.

**Try it 3: partition by hand.** The middle index is 2, so the pivot is 7. After swapping it to the end: `[9, 4, 2, 1, 8, 7]`.

| j | arr[j] | Less than 7? | Array after | i |
| --- | --- | --- | --- | --- |
| 0 | 9 | no | 9 4 2 1 8 7 | 0 |
| 1 | 4 | yes | 4 9 2 1 8 7 | 1 |
| 2 | 2 | yes | 4 2 9 1 8 7 | 2 |
| 3 | 1 | yes | 4 2 1 9 8 7 | 3 |
| 4 | 8 | no | 4 2 1 9 8 7 | 3 |
| end | | | 4 2 1 **7** 8 9 | |

The function returns 3.

**Try it 4: predict the time.** About 25 times the 10,000 result. Insertion sort on random data is O(n^2), so 5 times as much data means 5 x 5 = 25 times as much work. On one test machine, 10,000 numbers took 25 ms and 50,000 took 625 ms. Your times will differ; the ratio should be close to 25.

### Exit quiz

| Question | Answer | Why |
| --- | --- | --- |
| 1 | a | Binary search throws away half the range based on a comparison with the middle. That only works if everything to one side is smaller. |
| 2 | a | One linear search is O(n). Sorting alone is O(n log n), more than the whole linear search. |
| 3 | b | Each element is compared once with its left neighbour and never moves: n - 1 comparisons. |
| 4 | b | Partition only places the pivot. Both sides are still unsorted, and their sizes depend on the pivot. |
| 5 | b | An extreme pivot leaves one side empty, so the recursion goes n levels deep instead of about log2(n). |
| 6 | a | Insertion sort never moves an element past an equal one. Quicksort's long-distance swaps can. |
| 7 | a | The sorts change the array they are given. Without a copy, every run after the first would sort already sorted data. |
| 8 | b | Below the threshold, insertion sort's single loop is cheaper than many function calls. The pivots and stability are the same as quicksort's. |
