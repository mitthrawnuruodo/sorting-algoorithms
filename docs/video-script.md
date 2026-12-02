# Companion video script: Sorting algorithms

## Production notes

A companion explainer of about 16 minutes. It covers the same ideas as the article with different examples, so learners meet each idea twice in two forms. It contains no code walkthroughs; the article and the visualiser handle the code.

| | |
| --- | --- |
| Length | About 16 minutes in six segments; each segment works as a standalone clip |
| Presenters | One host (H). Segment 4 adds a second voice (G, a guest or colleague) for a short conversation; it can be done solo as a monologue |
| Visuals | Talking head or voice-over, physical props (cards, paper, people), and screen recordings of the [sorting visualiser](https://claude.ai/artifact/TGXNdMiQREbcrkWRckiiui) (the *Video: insertion* and *Video: quicksort* example buttons load the arrays used below) |
| Visualiser settings | Large-text mode on, speed set to slow, step manually with the arrow keys (or a presentation clicker) so the narration controls the pace |
| Examples | Deliberately different from the article: insertion sort uses `[7, 3, 9, 1, 5]`, quicksort uses `[6, 2, 8, 4, 9, 1, 7]` |

**Script format:** each segment is a table. *On screen* says what the viewer sees; *Spoken* is what H or G says. Stage directions are in italics.

**Accessibility:**

- Add captions.
- Say aloud anything important that appears on screen, e.g. "the pivot, 4, is now in place". Viewers who cannot see the colours still get the meaning.
- Never rely on colour alone. The visualiser also labels the pivot, i and j in text.

## Segment 1: Why sort? (about 3 min)

| On screen | Spoken |
| --- | --- |
| H to camera. Overlay: a game leaderboard scrolling, "1,000,000 players" | H: A game has a million players. Every time someone finishes a round, the leaderboard has to update, and you want to see your own rank instantly. How does it find you among a million names? It cheats, sort of: it keeps the list sorted. |
| Title card: "Sorting algorithms - the companion video" | |
| H at a bookshelf, or a photo of a messy shelf next to a tidy one | H: Imagine a bookshelf with a thousand books in random order. To find one book you check them one by one. With bad luck, that is all thousand. Now sort the shelf by author. You can jump to roughly the right place and you are done in seconds. |
| Text overlay: "Guess my number: 1 - 1,000,000" | H: Let us play a game. I am thinking of a number between one and a million. Each time you guess, I say higher or lower. How many guesses do you need? *Pause.* The smart move is to guess the middle, 500,000. Whatever I say, half the numbers are gone. Guess the middle of what is left, and half again. |
| Animation or whiteboard: a bar halving 20 times; counter 1 to 20 | H: Halve a million twenty times and you are down to one number. Twenty guesses, at most. That is binary search, and you can only play it when the numbers are in order. If I answered "higher" or "lower" about a shuffled list, the answers would be useless. |
| Two text lines: "Unsorted: up to 1,000,000 checks" / "Sorted: at most 20" | H: So sorting is an investment. You pay once to put things in order, and every search afterwards is almost free. In this video we will look at two ways to pay that price: one simple and one clever. And then we will cheat by combining them. |

## Segment 2: Insertion sort (about 3 min)

| On screen | Spoken |
| --- | --- |
| H at a desk with a small stack of exam papers, each with a big score written on it | H: Here is a teacher's problem. Exam papers come in one at a time, and I want the pile sorted by score at all times. |
| *H takes papers one by one and slides each into place in a pile on the desk* | H: First paper: 72. A pile of one is sorted. Next: 45. Lower, so it goes in front. Next: 88. Higher than everything, so it goes on the end; I only had to look once. Next: 60. I look back past 88, past 72, and stop at 45. In it goes. |
| Text overlay: "Insertion sort: take the next one, slide it back until it fits" | H: That is insertion sort. The pile on the left is always sorted. You take the next item and slide it back past everything bigger. |
| Screen recording: visualiser, Insertion sort, input `[7, 3, 9, 1, 5]`, step manually | H: Here it is with numbers. Take the 3, it is smaller than 7, so the 7 shifts right and the 3 drops in. The 9 is bigger than everything, so nothing moves. The 1 has to travel the whole way: 9, 7 and 3 all shift. Finally the 5 slides past 9 and 7 and stops at 3. Sorted. Watch the counters: 8 comparisons and 6 shifts. |
| Split screen: a chat app with message timestamps, two messages slightly out of order | H: When is this good? When the data is almost sorted already. Think of chat messages arriving over a network. Most arrive in order; now and then one is a little late. Insertion sort barely touches the ones in place, and nudges the late one back a step or two. |
| Visualiser: reversed input `[9, 7, 5, 3, 1]`, run at medium speed | H: And when is it bad? Give it everything backwards. Every single item has to travel all the way to the front. Double the number of items and the work roughly quadruples. That is what O(n squared) feels like. |
| Text overlay: "Great: small or nearly sorted. Bad: big and messy." | H: So insertion sort is simple, needs no extra memory, and is excellent for small or nearly sorted data. For a million shuffled numbers, it is hopeless. For that we need something cleverer. |

## Segment 3: Quicksort (about 4 min)

| On screen | Spoken |
| --- | --- |
| A group of 7-9 people standing in a random line (filmed, or illustrated as figures of different heights) | H: Here is a class that needs to line up by height. Insertion sort would mean everyone squeezing past everyone. Quicksort does something smarter. |
| *One person in the middle of the line steps forward* | H: Pick one person: the pivot. Let us take whoever happens to stand in the middle. Now everyone else does one simple thing: if you are shorter than the pivot, go left. If not, go right. |
| *People move to either side of the pivot* | H: Look at the pivot now. Everyone on the left is shorter, everyone on the right is taller. So the pivot is standing exactly where they belong in the final line. They never have to move again. |
| *The left group and right group each pick a new pivot and repeat* | H: The two groups are still messy inside, but they are smaller problems. Each group does exactly the same thing: pick a pivot, split around it. And again, and again, until every group is one person. One person is always in order. |
| Text overlay: "Pick a pivot. Split around it. Repeat on each side." | H: That is quicksort: divide and conquer. Each split does a little work for everyone, and the problems shrink fast. |
| Screen recording: visualiser, Quicksort, input `[6, 2, 8, 4, 9, 1, 7]`, step manually | H: In code, the middle element, 4, is the pivot. It is moved to the end, out of the way. Then the index j walks through the array, and every time it finds something smaller than 4, here the 2 and the 1, that element is swapped into the smaller-than zone on the left. At the end, the pivot swaps into place. 4 lands at index 2, with 2 and 1 to the left and the rest to the right. Now the same happens on each side. |
| Back to the people. *The pivot chosen is always the tallest person* | H: But there is a trap. What if we are unlucky, and every time we pick the tallest person as pivot? Everyone goes left. Nobody goes right. We have done a lot of work and only placed one person. |
| Text overlay: "Bad pivot every time: n rounds instead of log n" | H: Do that every round and quicksort becomes as slow as insertion sort, and with a big list, worse: the program runs out of memory for all those unfinished rounds and crashes. That really happens when you pick the last element as pivot and give it a list that is already sorted. Picking the middle element avoids that case. Not every case, as you will find out in the exercise. |
| Text overlay: "Average: O(n log n). Worst: O(n^2)." | H: With reasonable pivots, quicksort needs about n log n steps. For a million items that is around 20 million, against hundreds of billions for insertion sort. |

## Segment 4: Conversation - where quicksort came from, and three myths (about 3 min)

A relaxed two-person segment: H and G (a colleague or guest) sit together. G asks the questions a learner would ask. It can be recorded as an audio-style chat over the visualiser or as two people on camera.

| On screen | Spoken |
| --- | --- |
| H and G, two-shot. Lower third: "Tony Hoare, 1959" | G: So who came up with quicksort? It sounds like something from a textbook committee. |
| Photo or illustration: Moscow State University, a reel of magnetic tape | H: One person, Tony Hoare, a British computer scientist, in 1959. He was in Moscow studying machine translation, Russian to English. The dictionary was stored on magnetic tape, and tape can only be read from start to end. So the sensible thing was to sort the words of each sentence alphabetically first, then look them all up in a single pass along the tape. |
| | G: And he just invented quicksort on the spot? |
| Text overlay: "Idea 1: time proportional to n squared. Idea 2: quicksort." | H: Not quite. His first idea took time proportional to the square of the sentence length, much like insertion sort. Quicksort was his second idea. He published it in 1961 and 1962, and he later won the Turing Award, the biggest prize in computer science. Sixty-odd years on, variants of it still sit inside the sort functions of programming languages. |
| Text overlay: "Myth 1: O(n^2) is always slower" | G: Okay, myths. I always assumed O(n squared) is just bad. |
| | H: For big inputs, yes. For ten items, no. Big O tells you how the work grows, not how fast each step is. Insertion sort's steps are tiny, and quicksort pays for every function call. On a handful of items insertion sort wins, and that is exactly the trick in the exercise. |
| Text overlay: "Myth 2: I ran it once, so I know how fast it is" | G: Second one: I run my code, it says 12 milliseconds, done. |
| | H: Run it again and it might say 9, or 15. The computer is doing other things, and JavaScript optimises code while it runs. One measurement is an anecdote. We will fix that in a minute. |
| Text overlay: "Myth 3: hand-written beats built-in" | G: Last one. If I write my own quicksort, is it faster than the built-in sort? |
| | H: Sometimes, on plain numbers, yes, and that surprises people. But the built-in one handles any data, keeps equal items in order, and does not fall over on awkward input. Yours might. You will see exactly that in the exercise. For real code, use the built-in sort. Write your own to understand it. |

## Segment 5: Timing code - the stopwatch problem (about 2 min)

| On screen | Spoken |
| --- | --- |
| H to camera, holding a stopwatch (or phone timer) | H: How do you find out which sort is faster? Time them, obviously. But timing code is like timing people: easy to do badly. |
| Illustration: a messy room, then the same room tidy | H: Rule one. Say I time you tidying a messy room. Then I time you again in the same room. Of course you are faster the second time: it is already tidy. Sorting is the same. Our sorts change the array they are given, so every timed run needs its own fresh, messy copy. |
| Illustration: two people tidying two different rooms | H: Rule two follows: to compare two people, give them identical rooms. Every algorithm gets a copy of the same data. Otherwise you are comparing rooms, not people. |
| Illustration: a runner stretching | H: Rule three: warm up. JavaScript engines start by running your code slowly, watch which parts are used a lot, then compile those parts into fast machine code. So the first run is often the slowest. Do one practice run you do not count. |
| Text overlay: "14.2  15.9  13.9  13.2  13.8" with the middle value highlighted after sorting | H: Rule four: one measurement is not enough. These are five runs of the same sort on the same data, in milliseconds. They differ, because the computer is busy with other things too. Sort the times and take the middle one, the median. One unlucky spike does not move the median, but it does move the average. |
| Text overlay: "Rule 5: check it actually sorted" | H: And rule five, the embarrassing one: check the result. A sort that finishes in no time because it does nothing is not fast. It is broken. |
| Text overlay: the five rules as a list | H: The article gives you a small helper function that follows all five rules, so you can concentrate on the sorting. |

## Segment 6: The challenge - sorting the post (about 1.5 min)

| On screen | Spoken |
| --- | --- |
| Illustration or photo: a postal sorting room with a big heap of letters | H: Last picture. A post office gets a mountain of letters. Nobody sorts a mountain one letter at a time. First they split it roughly: north, south, east, west. Then each pile is split again, by town. That is quicksort thinking. |
| *Close-up: one small pile of a dozen letters, sorted by hand* | H: But when a pile is down to a dozen letters, nobody sets up another round of splitting. You just sort those few by hand, quickly, in your fingers. That is insertion sort thinking. Use the clever method while the piles are big, and the simple method once they are small. |
| Text overlay: "Quicksort for big piles + insertion sort for small piles = hybrid" | H: Your challenge is to build exactly that: a quicksort that hands small pieces to insertion sort. Then you race it against the two originals on different kinds of data. |
| Text overlay: "Question: how small is small?" | H: How small should "small" be? Five items? Fifty? Five hundred? Do not guess: measure it. |
| H to camera | H: And a warning. One of your sorts is going to crash on one of the data sets. When it does, do not just fix it. Work out *why*, because that is the most interesting part. |
| End card: "Read the article - Try the visualiser - Take the exit quiz" | H: The article has the code and the full exercise. The visualiser lets you step through everything you have seen here, at your own pace. And when you are done, test yourself with the exit quiz. Happy sorting. |
