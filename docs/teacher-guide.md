# Teacher guide: Sorting algorithms - insertion sort, quicksort and a hybrid

## Materials

The lesson has four parts. This guide is for the teacher; the other three are for learners.

| Material | For | Use it for |
| --- | --- | --- |
| [Article: Sorting algorithms](https://claude.ai/artifact/TLLs78RezcwqVHGw6LAnjJ) | Learners | Main text, all code, Try it activities, the exercise, exit quiz and answers. Doubles as lecture notes |
| [Sorting visualiser](https://claude.ai/artifact/TGXNdMiQREbcrkWRckiiui) | Everyone | Step-through of insertion sort, quicksort (middle or last pivot) and the hybrid, with code highlighting and counters. Projector in class, self-study online, screen recording for the video. The interactive exit quiz is on its [quiz tab](https://claude.ai/artifact/TGXNdMiQREbcrkWRckiiui#quiz) |
| [Companion video script](https://claude.ai/artifact/MoRkGhKtnKNUZLxH5GJKyr) | Teacher, to record | A 16-minute explainer with different examples from the article |
| This teacher guide | Teacher | Timeline, delivery notes, model answers and sample results |

**Visualiser tips for class:** switch on *Large text*, step with the arrow keys or a presentation clicker, and use the example buttons to load the exact arrays from the article (*Article*, *Try it 3*) and the video. To demo the worst case, choose Quicksort, pivot *Last element*, the *Sorted* example, and jump to the end: recursion depth equals the array length.

## Overview

One lesson that takes learners from "why sort at all" to building, timing and analysing three sorting algorithms in plain JavaScript (Node). Intended as lesson 2 after a lesson on searching, but the opening recap is enough to stand alone.

**Assumed knowledge:** variables, loops, arrays, functions and basic recursion. Big O has been introduced (or is introduced briefly in the recap).

**Learning outcomes.** By the end, learners can:

1. Explain why sorted data matters, using binary search as the example.
2. Describe, trace and implement insertion sort and quicksort.
3. State best, average and worst case complexity for both, and explain what causes each case.
4. Time code reliably in JavaScript (warm-up, repeated runs, median, fresh copies of the data).
5. Build a hybrid quicksort that hands small partitions to insertion sort, benchmark it, and explain the results.

**Language and setup:** plain JavaScript as ES modules, run with Node 18 or newer (`performance.now()` is global). No libraries. Put `{"type": "module"}` in `package.json`, or use the `.mjs` extension.

**Using the plan in three formats**

| Format | How to use it |
| --- | --- |
| In-class lecture (150 min) | Follow the timeline. Use the article as lecture notes, the visualiser on the projector for every trace, and live-code each implementation. |
| Online, asynchronous | Learners read the article, watch the companion video and use the visualiser. Every activity has an on-your-own version, and results are shared in a discussion thread (see Active learning, online delivery and UDL). |
| Pre-recorded lecture | Record the in-class version in 5 clips, one per Part, with the visualiser screen-recorded for the traces. The companion video is a separate, shorter explanation with different examples. |

## Timeline

About 130 minutes of teaching plus two 10-minute breaks. The main exercise starts in class and is finished as follow-up work.

| Time | Block | Activity | Article |
| --- | --- | --- | --- |
| 0:00-0:10 | Part 1: Recap and why sort | Linear vs binary search, Big O refresher. **Think-pair-share:** Try it 1, is sorting worth it? (4 min) | Section 1 |
| 0:10-0:15 | Part 1: Properties of sorts | In-place, stable, comparison-based, adaptive | Section 1 |
| 0:15-0:40 | Part 2: Insertion sort | Card-hand analogy, trace in the visualiser, live-code, complexity. **Predict-run-explain:** Try it 2, count the work (5 min) | Section 2 |
| 0:40-0:50 | Break 1 | | |
| 0:50-1:25 | Part 3: Quicksort | Divide and conquer, partition trace in the visualiser, live-code, pivot choice, worst-case demo. **Think-pair-share:** Try it 3, partition by hand, then swap papers (5 min) | Section 3 |
| 1:25-1:45 | Part 4: Comparison and timing | Strengths and weaknesses, timing rules. **Predict-run-explain:** Try it 4, closest guess in the room wins (3 min) | Sections 4, 5 |
| 1:45-1:55 | Break 2 | | |
| 1:55-2:15 | Part 5: Main exercise | Build the hybrid, predict winners, run the benchmark | Section 6 |
| 2:15-2:25 | Share results | Learners add 100k results and best threshold to the shared table; discuss the spread and the crash | Section 6, Task 4 |
| 2:25-2:30 | Exit quiz | 8 questions in the visualiser's quiz tab; revisit any question fewer than half the class got right | Section 7 |

## Active learning, online delivery and UDL

Every activity in the article exists in two versions: think-pair-share in class, and predict-commit-check for learners working alone. The shared results thread replaces the classroom discussion for asynchronous groups.

### Two patterns used throughout

- **Think-pair-share** (Try it 1 and 3): one minute alone, two minutes with a neighbour, then two or three pairs share with the room. Online and live, use breakout rooms of two or three.
- **Predict-run-explain** (Try it 2 and 4, and the benchmark in Task 2): everyone writes a prediction *before* running code, then explains the gap between prediction and result. The written prediction is the point; without it learners rationalise afterwards.

### Online, asynchronous learners

| Classroom element | Asynchronous replacement |
| --- | --- |
| Think alone, then pair | Predict, commit, check: write the prediction and a two-sentence reason, then open the answer at the end of the article |
| Pair discussion | Explain it out loud to a rubber duck, or use the AI sparring prompt in the article's introduction (it asks questions and refuses to give answers) |
| Swap papers and check (Try it 3) | Check the trace step by step in the visualiser with your own input array |
| Share with the room / collect results | A course discussion thread: each learner posts their 100k results, best threshold, machine and Node version, and one surprise, then replies to at least one other post |
| Exit quiz with show of hands | The visualiser's quiz tab gives instant feedback and explanations; learners use the self-check table in section 7 to decide what to reread |

**Before the lesson:** create the discussion thread (asynchronous) or a shared table with columns Name, Machine, Node version, Random, Nearly sorted, Reversed, Few unique, Best threshold (in class). Post a link to it in the course page next to the article.

The spread of results across machines is itself useful: it shows learners why ratios matter more than absolute times.

### UDL mapping

The materials cover all three principles of Universal Design for Learning:

| Principle | How this lesson provides it |
| --- | --- |
| Engagement (the why) | Real-world hooks (leaderboards, search, V8's own sort history); a deliberate crash to discover; stretch goals for learners who want more; choice of working with others or alone |
| Representation (the what) | The same ideas as prose, trace tables, runnable code, an interactive visualiser and a companion video with different examples |
| Action and expression (the how) | Learners may hand in the Task 5 analysis as a written text, a short screen recording talking through their results, or an annotated code file. Assess the reasoning, not the format |

## Part 1: Why sort? (15 min)

Sorting is worth the effort because sorted data can be searched, merged, deduplicated and ranked far faster than unsorted data.

**Recap: two ways to search.** Linear search checks every element until it finds the target: O(n). Binary search halves the remaining range each step: O(log n). On 1,000,000 elements that is up to 1,000,000 checks versus at most 20. The catch: binary search only works on sorted data.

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
  return -1;
}
```

**Discussion question:** if you search a list only once, is it worth sorting it first? (No: sorting costs at least O(n log n), more than one O(n) linear search. If you search it many times, yes.)

**Big O refresher.** Show how the growth rates feel at n = 1,000,000:

| Growth | Name | Rough operations at n = 1,000,000 |
| --- | --- | --- |
| O(log n) | Logarithmic | 20 |
| O(n) | Linear | 1,000,000 |
| O(n log n) | Linearithmic | 20,000,000 |
| O(n^2) | Quadratic | 1,000,000,000,000 |

**Properties of sorting algorithms** (introduce the words now, use them all lesson):

- **In-place:** sorts within the original array, needing little extra memory.
- **Stable:** equal elements keep their original order. Matters when sorting objects, e.g. students by grade, then by name.
- **Comparison-based:** only ever asks "is a less than b?". No comparison sort can beat O(n log n) on average.
- **Adaptive:** runs faster when the input is already partly sorted.

## Part 2: Insertion sort (25 min)

Insertion sort grows a sorted section at the front of the array, inserting one new element at a time into its correct place. It is O(n^2) in general but very fast on small or nearly sorted arrays.

**Analogy:** sorting a hand of playing cards. Pick up one card at a time and slide it left until it sits next to a smaller card.

**Whiteboard trace** on `[5, 2, 4, 6, 1, 3]` (the bar separates the sorted part from the rest):

| Step | Take | Shifted right | Array after |
| --- | --- | --- | --- |
| start | | | 5 \| 2 4 6 1 3 |
| 1 | 2 | 5 | 2 5 \| 4 6 1 3 |
| 2 | 4 | 5 | 2 4 5 \| 6 1 3 |
| 3 | 6 | nothing | 2 4 5 6 \| 1 3 |
| 4 | 1 | 6, 5, 4, 2 | 1 2 4 5 6 \| 3 |
| 5 | 3 | 6, 5, 4 | 1 2 3 4 5 6 |

Point out step 3: an element already in place costs one comparison and no shifts. That is why insertion sort is adaptive.

**Implementation.** The optional `lo` and `hi` parameters let it sort just a slice of the array. They are not needed yet, but the hybrid in Part 5 depends on them, so build them in now.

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

Teaching notes: it shifts rather than swaps (one write per step instead of three), and `arr[j] > current` (not `>=`) is what keeps it stable.

**Complexity**

| Case | When | Time |
| --- | --- | --- |
| Best | Already sorted | O(n) |
| Average | Random order | O(n^2) |
| Worst | Reverse sorted | O(n^2) |
| Memory | | O(1) extra, in-place |

Properties: in-place, stable, adaptive, very low overhead per step.

## Part 3: Quicksort (35 min)

Quicksort picks a pivot, moves everything smaller to its left and everything larger to its right, then sorts the two sides recursively. It averages O(n log n) and is one of the fastest general-purpose sorts in practice.

**Divide and conquer in three steps:**

1. **Choose a pivot** (here: the middle element).
2. **Partition:** rearrange so smaller elements come before the pivot and the rest after. The pivot is now in its final position.
3. **Recurse** on the left part and the right part. A part with 0 or 1 elements is already sorted (base case).

**Whiteboard trace of one partition** on `[5, 2, 4, 6, 1, 3]`. The middle element is 4. Swap it to the end so it is out of the way: `[5, 2, 3, 6, 1, 4]`. Then walk `j` through the array, keeping `i` as the boundary of the "smaller than pivot" zone:

| j | arr[j] | Less than 4? | Action | Array after | i |
| --- | --- | --- | --- | --- | --- |
| 0 | 5 | no | | 5 2 3 6 1 4 | 0 |
| 1 | 2 | yes | swap arr[0], arr[1] | 2 5 3 6 1 4 | 1 |
| 2 | 3 | yes | swap arr[1], arr[2] | 2 3 5 6 1 4 | 2 |
| 3 | 6 | no | | 2 3 5 6 1 4 | 2 |
| 4 | 1 | yes | swap arr[2], arr[4] | 2 3 1 6 5 4 | 3 |
| end | | | swap pivot into arr[3] | 2 3 1 **4** 5 6 | |

The pivot 4 is now at index 3 for good. Recurse on `[2, 3, 1]` and `[5, 6]`.

**Implementation** (Lomuto partition scheme, middle pivot):

```js
function partition(arr, lo, hi) {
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

**Pivot choice is everything.** If the pivot is always the smallest or largest element, one side is empty and the other has n - 1 elements. That gives n levels of recursion and O(n^2) time. Show this live: change the pivot to `arr[hi]` (last element) and sort an already sorted array of 20,000 numbers. It either becomes very slow or crashes with `RangeError: Maximum call stack size exceeded`. Taking the middle element fixes sorted and reversed input. Common alternatives are a random pivot or median-of-three.

Tell learners there is still one kind of input that breaks this version. They will find it in the exercise.

**Complexity**

| Case | When | Time |
| --- | --- | --- |
| Best | Pivot splits evenly every time | O(n log n) |
| Average | Random input | O(n log n) |
| Worst | Pivot is always an extreme value | O(n^2) |
| Memory | Recursion stack | O(log n) on average, O(n) worst |

Properties: in-place, not stable (the long-range swaps reorder equal elements), not adaptive.

## Part 4a: Strengths and weaknesses (8 min)

Neither algorithm wins everywhere: quicksort wins on large random data, and insertion sort wins on small or nearly sorted data. That split is exactly what the hybrid exploits.

| | Insertion sort | Quicksort |
| --- | --- | --- |
| Average time | O(n^2) | O(n log n) |
| Worst time | O(n^2), reversed input | O(n^2), bad pivots |
| Nearly sorted input | Excellent, close to O(n) | No benefit |
| Small arrays (under ~30) | Very fast: tight loop, no recursion | Slower: function-call overhead per tiny partition |
| Extra memory | O(1) | O(log n) stack, O(n) worst |
| Stable | Yes | No |
| Simple to get right | Yes | Fiddly: off-by-one errors, pivot choice, duplicates |

**Where they turn up in real life:** most production sort functions are hybrids. V8 (the engine in Chrome and Node) uses TimSort for `Array.prototype.sort`, which combines merge sort and insertion sort. C++ `std::sort` is usually introsort: quicksort, switching to heapsort if recursion gets too deep, and to insertion sort for small ranges.

## ~~Part 4b: Measuring performance in JavaScript (12 min)~~

~~A single stopwatch reading is close to meaningless. Reliable timing needs a warm-up, several runs on fresh copies of the same data, a correctness check, and the median as the result.~~

~~**The tool:** `performance.now()` returns milliseconds as a decimal number with sub-millisecond resolution. It is global in browsers and in Node 16+. Subtract two readings to get elapsed time. (`console.time()` / `console.timeEnd()` works for quick checks but gives you nothing to calculate with.)~~

~~**Five rules, each with the mistake it prevents:**~~

1. ~~**Sort a fresh copy every run.** The sorts work in place, so the second run would sort already sorted data. Use `data.slice()` and copy *outside* the timed section.~~
2. ~~**Same data for every algorithm.** Generate each data set once, then give each algorithm its own copy. Otherwise you are comparing data, not algorithms.~~
3. ~~**Warm up first.** V8 starts by interpreting a function and only compiles optimised machine code once the function has run a while (JIT compilation). The first run is often noticeably slower. Do one untimed run first.~~
4. ~~**Repeat and take the median.** Garbage collection and other processes cause spikes. The median ignores one-off outliers better than the average does.~~
5. ~~**Check the result.** A fast sort that does not sort is worthless. Check the output after every timed run, outside the timer.~~

**A ready-made timing helper** (give this to learners; it is not the point of the lesson to write it):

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

**Bonus pitfall to demonstrate:** `[10, 9, 1].sort()` returns `[1, 10, 9]`. Without a compare function the built-in sort compares numbers as strings. Always pass `(a, b) => a - b` for numbers.

**Live demo (3 min):** time `insertionSort` on random arrays of 1,000, 10,000 and 50,000 numbers. Ask the room to predict the time for 50,000 from the 10,000 result before running it. Five times the data should take about 25 times as long, which is what O(n^2) means in practice.

## Warm-up exercises

Two short exercises, 5 minutes each, done in pairs. They check understanding before moving on and also serve as pause points in the video version.

In the article these are Try it 2 and Try it 3. Try it 1 (is sorting worth it?) and Try it 4 (predict the time) are short extras listed in the timeline. Learner-facing answers to all four, and to the exit quiz, are in section 8 of the article.

**Warm-up 1 (end of Part 2): count the work.** Add two counters to `insertionSort`: one for comparisons and one for shifts. Return them, or log them. Before running anything, predict the counts for 1,000 elements that are (a) already sorted, (b) reverse sorted, (c) random. Then run it.

Expected answers: sorted gives 999 comparisons and 0 shifts. Reversed gives 499,500 of each (n(n-1)/2). Random gives roughly 250,000 of each, about half the worst case. Use this to make O(n) best case and O(n^2) worst case concrete.

**Warm-up 2 (end of Part 3): trace a partition.** On paper, run one `partition` call (middle pivot, Lomuto) on `[9, 4, 7, 1, 8, 2]`. Write the array after each swap and give the returned index. Then check your answer with `console.log`.

Expected answer: the pivot is 7. After moving it to the end: `[9, 4, 2, 1, 8, 7]`. Final array `[4, 2, 1, 7, 8, 9]`, returned index 3.

**Extra for fast pairs:** add a `depth` parameter to `quickSort` and record the maximum recursion depth. Compare it on a sorted array of 1,000 elements with a middle pivot and with a last-element pivot (about 10 levels versus 1,000).

## Part 5: Main exercise - the hybrid quicksort (25 min in class, then follow-up)

Learners build a quicksort that hands small partitions to insertion sort, benchmark it against the two pure algorithms on four kinds of data, and explain what they see.

**Starting point:** `sorts.js` containing `insertionSort`, `partition` and `quickSort` as written in class, plus `bench-utils.js` from Part 4b.

### Task 1: Build `hybridSort`

Quicksort spends most of its calls on tiny partitions, and each call has a cost. Below a threshold size, insertion sort is faster. Complete this function:

```js
export function hybridSort(arr, lo = 0, hi = arr.length - 1, threshold = 16) {
  // 1. If the range lo..hi holds `threshold` elements or fewer,
  //    sort it with insertionSort(arr, lo, hi) and return.
  // 2. Otherwise partition, exactly as quickSort does.
  // 3. Recurse into both halves with hybridSort (pass the threshold on).
  return arr;
}
```

Check it with `isSorted` on a random array of 100,000 numbers before timing anything.

### Task 2: Benchmark the three algorithms

Use these data generators:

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

Write `bench.js` that, for each data set, times `insertionSort`, `quickSort` and `hybridSort` with `timeSort` and prints one row per data set with `console.table`. Requirements:

- Sizes: 10,000 and 100,000 for all three. Add 1,000,000 for quicksort and hybrid only. Insertion sort on 1,000,000 random numbers would take hours.
- Wrap each timing in `try...catch` and record the error message instead of a time, so one failure does not stop the whole run.
- Also time the built-in sort as a reference: `(a) => a.sort((x, y) => x - y)`.

### Task 3: Find the best threshold

Time `hybridSort` on the same 1,000,000-element random array with thresholds 1, 4, 8, 16, 32, 64, 128 and 256. To pass the threshold through `timeSort`, wrap it: `(a) => hybridSort(a, 0, a.length - 1, t)`.

### Task 4: Share results

Learners add their 100,000-element results and best threshold to the shared table (in class) or post them to the discussion thread (asynchronous). See Active learning, online delivery and UDL.

### Task 5: Analyse

Write a short analysis (one paragraph per question is enough):

1. How much faster is the hybrid than plain quicksort on random data? Why?
2. Which threshold was fastest? What happens when it is too small, and when it is too large?
3. Insertion sort was fast on one data set. Which one, and why?
4. Something should have crashed. Which algorithm, on which data, with what error? Explain the cause. (Hint: what does `partition` do with elements that are *equal* to the pivot?)
5. How does your fastest sort compare to the built-in sort? Suggest reasons for the difference.
6. When does 10 times more data mean about 10 times more time, and when does it mean 100 times more?

### Stretch goals

- Fix the crash from question 4 with **three-way partitioning**: split into less than, equal to and greater than the pivot, and recurse only into the outer two parts.
- Recurse into the smaller part and loop over the larger one. This caps stack depth at O(log n) whatever the pivot.
- Make the sorts accept a compare function so they can sort objects, e.g. `(a, b) => a.grade - b.grade`. Is your hybrid stable?
- Run the benchmark in a browser too (Chrome and Firefox use different engines). Do the rankings change?

## Facilitator notes: reference solution and sample results

The reference implementation was run on Node 22 (2 December 2026). The hybrid beat plain quicksort by about 30% on 1,000,000 random numbers, and both pure quicksort variants crashed on 100,000 values with many duplicates. Absolute times will differ on learners' machines; the ratios should not.

The article contains no model answers for the Task 5 analysis, so the answers below can be released after the deadline. The exit quiz answer key is in the article's section 8 and in the visualiser's quiz tab.

**Reference solution, Task 1:**

```js
export function hybridSort(arr, lo = 0, hi = arr.length - 1, threshold = 16) {
  if (hi - lo + 1 <= threshold) {
    insertionSort(arr, lo, hi);
    return arr;
  }
  const p = partition(arr, lo, hi);
  hybridSort(arr, lo, p - 1, threshold);
  hybridSort(arr, p + 1, hi, threshold);
  return arr;
}
```

**Sample results, n = 100,000** (median of 3 runs after warm-up, milliseconds):

| Data set | Insertion | Quicksort | Hybrid (16) | Built-in |
| --- | --- | --- | --- | --- |
| Random | 2,524 | 12.0 | 10.3 | 25.9 |
| Nearly sorted | 65.1 | 7.9 | 5.2 | 5.4 |
| Reversed | 5,320 | 5.3 | 3.5 | 1.5 |
| Few unique (0-9) | 2,237 | stack overflow | stack overflow | 15.7 |

At n = 1,000,000 random: quicksort 191 ms, hybrid 130 ms, built-in 340 ms. Insertion sort on random data took 0.25 ms at 1,000, 25 ms at 10,000 and 625 ms at 50,000: 10 times the data gives 100 times the time.

**Threshold sweep** (1,000,000 random): the fastest thresholds were 32 and 64 (119 and 117 ms). A threshold of 1 (pure quicksort) took 179 ms, and 256 took 159 ms. Expect a flat best region from about 16 to 64 rather than one sharp winner, and some noise between runs.

**Model answers for the analysis questions:**

1. **Hybrid vs quicksort:** most of quicksort's recursive calls are on very small partitions, and each call has function-call overhead. Insertion sort handles those small ranges in one tight loop.
2. **Threshold:** too small and you keep the call overhead. Too large and insertion sort's O(n^2) cost per partition takes over. The best point depends on the engine and CPU.
3. **Insertion sort's good case:** nearly sorted data. Each element moves only a short distance, so it runs close to O(n). Note that even here it lost to quicksort: 1% swaps at random positions still move some elements a long way.
4. **The crash:** quicksort and hybrid on few-unique data, `RangeError: Maximum call stack size exceeded`. `partition` sends everything equal to the pivot to the right side. With only 10 distinct values, most partitions are "nothing smaller, almost everything equal", so each call removes only one element. Recursion depth becomes close to n, which overflows the stack, and time becomes O(n^2).
5. **Built-in sort:** slower than the hand-written sorts on random numbers, because it calls the compare function for every comparison and is a general-purpose, stable sort (TimSort). It is fastest on reversed and nearly sorted data, because TimSort detects runs that are already in order. It also survives duplicates. Learners should conclude that the built-in sort is the right default, and hand-written sorts win only on narrow, known cases.
6. **Scaling:** O(n log n) algorithms grow a little more than 10 times per 10 times the data. Insertion sort on random or reversed data grows 100 times.

**Stretch solution: three-way partitioning, smaller-side recursion, insertion-sort cut-off.** This handled 1,000,000 few-unique values in 38 ms. It was slower than the plain hybrid on random data (264 ms vs 130 ms), which is a good discussion point: robustness costs something.

```js
export function quickSort3(arr, lo = 0, hi = arr.length - 1, threshold = 16) {
  while (hi - lo + 1 > threshold) {
    const pivot = arr[lo + Math.floor((hi - lo) / 2)];
    let lt = lo, i = lo, gt = hi;
    // Invariant: arr[lo..lt-1] < pivot, arr[lt..i-1] == pivot, arr[gt+1..hi] > pivot
    while (i <= gt) {
      if (arr[i] < pivot) { [arr[lt], arr[i]] = [arr[i], arr[lt]]; lt++; i++; }
      else if (arr[i] > pivot) { [arr[i], arr[gt]] = [arr[gt], arr[i]]; gt--; }
      else i++;
    }
    // Recurse into the smaller side, loop on the larger: stack depth O(log n)
    if (lt - lo < hi - gt) { quickSort3(arr, lo, lt - 1, threshold); lo = gt + 1; }
    else { quickSort3(arr, gt + 1, hi, threshold); hi = lt - 1; }
  }
  insertionSort(arr, lo, hi);
  return arr;
}
```

**Common problems to watch for in class:**

- Timing includes `data.slice()` or data generation, which inflates every result equally and hides differences.
- The same array is sorted by all algorithms in turn, so only the first one gets unsorted input.
- `insertionSort` ignores `lo` and always starts at index 1. The hybrid then re-sorts the whole array from the start for every small partition and becomes extremely slow, though still correct.
- Off-by-one in the threshold test (`hi - lo` vs `hi - lo + 1`). Harmless for correctness, but worth asking learners which one matches "number of elements".
- Learners interpret one noisy run. Ask them to rerun and see how much the numbers move.
