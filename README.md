# SynapseLearning

An AI course for high school students, designed to feel like a good magazine instead of a textbook.

**Made by [X3KLE](https://github.com/X3KLE)**

![SynapseLearning's home page](images/home.png)

## Try the ideas, don't just read them

![Moving the temperature slider changes how likely each word is](videos/temperature.gif)

**Next-Token Explorer.** AI writes one piece of a word at a time, choosing from a list of likely options. Move the "temperature" slider and watch it go from predictable to random. The starting scores are made up for teaching, but the math is the same kind real models use.

## A look around

| First lesson | Lab |
|---|---|
| ![Lesson 1.1, What AI is and what it isn't](images/first-lesson.png) | ![The Next-Token Explorer lab](images/next-token-explorer.png) |
| **Modules** | **Dashboard** |
| ![Three modules](images/modules.png) | ![Progress dashboard](images/dashboard.png) |

## How it's built

- **A design system from scratch.** Colors, type and spacing are defined once and shared by every page, with separate light and dark themes.
- **Lessons as content, not code.** Each lesson is a text file with interactive pieces inside. The build checks that each goal is tested by a question and every answer has an explanation, and stops if one is missing.
- **Quizzes that teach.** Every question is tied to one of the lesson's goals, and every answer comes with an explanation.
- **A progress system with no server.** XP, levels and badges live in your browser. A backup code moves them to another device.
- **Progress that can't be broken.** Everything saved is checked when it loads, and bad dates, unknown lessons and impossible scores are dropped.
- **A reviewer mode.** Reviewers can load sample progress without touching anyone's real progress.
- **Private and fast.** Pages are built ahead of time and fonts come from the site itself. There are no accounts, trackers or cookies.

## Testing

42 automated tests cover the progress system and the lab's math, and all of them pass. Another check goes through the finished site and fails on any broken internal link.

## Where it stands

This one is early. The design, the progress system, the first lesson and the first lab are done. Sixteen lessons and five labs are planned in total, and the unfinished ones are marked "In development" on the site.

![Labs page showing which labs are still in development](images/labs.png)

## Built with

Astro, TypeScript, MDX, Zod and hand-written CSS, hosted on Vercel. No templates or website builders.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
