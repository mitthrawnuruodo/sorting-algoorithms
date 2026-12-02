# Sorting algorithms - a complete lesson

This repository holds a ready-to-use lesson on **sorting algorithms**: how computers put things in order, and how to tell which method is fastest. It covers two classic methods, insertion sort and quicksort, and ends with an exercise where learners combine them and measure the result.

Everything here can be used as it is. You do not need to install anything or know how to program to read the materials or use the visualiser.

*Made with an AI assistant (Claude) during a teacher course on teaching with AI in Kraków, December 2026. See [About this project](#about-this-project) for details.*

## What is in here

| File | What it is | Who it is for |
| --- | --- | --- |
| [`index.html`](https://sorting-algoorithms.netlify.app) | **The sorting visualiser.** An interactive web page that shows, step by step, how each sorting method moves the numbers around. It also contains an 8-question quiz. | Everyone |
| [`docs/article.md`](docs/article.md) | **The article.** The main lesson text: explanations, examples, short activities, the main exercise, the quiz and the answers. | Learners (and teachers as lecture notes) |
| [`docs/teacher-guide.md`](docs/teacher-guide.md) | **The teacher guide.** A 2.5-hour lesson plan with timings, tips for teaching in class and online, sample results and model answers. | Teachers |
| [`docs/video-script.md`](docs/video-script.md) | **The video script.** A script for a 16-minute companion video that explains the same ideas with everyday examples. | Whoever records the video |

## How to use the visualiser

**Online:** open <https://sorting-algoorithms.netlify.app>. The quiz is at <https://sorting-algoorithms.netlify.app/#quiz>.

**On your own computer:** download `index.html` and double-click it. It opens in your web browser and works without an internet connection (it just uses a plainer font).

Once it is open:

1. Choose a method in the **Algorithm** menu: insertion sort, quicksort, or the hybrid (a mix of both).
2. Pick one of the **Examples** buttons, or type your own list of numbers and press **Load**.
3. Press **Next** to move one step forward, or **Play** to watch it run by itself. **Back** steps backwards, so you can replay any moment.
4. Watch the bars move. The text under the bars explains each step in plain words, and the code on the right highlights the line being run.

Colours and labels:

- **Red** is the pivot (quicksort) or the number being moved (insertion sort).
- **Blue** is the number being compared right now.
- **Dark** bars have reached their final place.
- The letters **i** and **j** under the bars are the two positions the code is keeping track of.

Useful extras:

- **Large text** makes everything bigger, for projectors and screen recordings.
- Keyboard: **Right arrow** or **Page Down** for the next step, **Left arrow** or **Page Up** to go back, **Space** to play or pause. A presentation clicker works too.
- The **Exit quiz** tab at the top has eight questions. Each answer is marked straight away with a short explanation.

## How to read the documents

The `.md` files in the `docs` folder are written in Markdown, a simple text format. On GitHub, click a file and it is shown as a normal formatted page with headings, tables and code. You can also open the files in any text editor.

**Suggested order for learners:** read the article from the start and keep the visualiser open beside it. Each "Try it" activity has a version for class and a version for working alone. Answers are at the end of the article; write your own answer down before you look.

**Suggested order for teachers:** start with the teacher guide. It explains how the four parts fit together and has a minute-by-minute plan.

## What learners need for the exercise

Reading and the visualiser need nothing but a browser. The programming exercise in section 6 of the article needs [Node.js](https://nodejs.org/) version 18 or newer, plus a code editor. All code is plain JavaScript with no extra libraries.

## Links

- Visualiser: <https://sorting-algoorithms.netlify.app>
- Exit quiz: <https://sorting-algoorithms.netlify.app/#quiz>
- [Article](docs/article.md), [teacher guide](docs/teacher-guide.md) and [video script](docs/video-script.md)

## About this project

This lesson was made during *Learning Together: Teaching with AI, Tools & Techniques*, a course for teachers in Kraków in December 2026. The participants are teachers from many countries and subjects, and the course covers, among other things, Universal Design for Learning and designing student-centred lesson plans with AI.

The materials are an example of what one teacher and an AI assistant (Claude, by Anthropic) can produce together in a single working session: an article, a teacher guide, a video script and an interactive visualiser, all built around one lesson plan. The teacher set the goals and made the teaching choices; the AI drafted the text and the code. The code examples and the timings in the teacher guide were tested by running them.
