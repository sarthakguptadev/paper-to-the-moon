# Paper to the Moon

How many times would you have to fold a sheet of paper for it to reach the Moon?

Make a guess, then drag the slider and watch the stack grow past a phone, Qutub Minar, Burj Khalifa, Mount Everest, the ISS and finally the Moon. (Spoiler: it's way fewer folds than you think.)

**Try it:** [sarthakgupta.dev/exp/paper-to-the-moon](https://sarthakgupta.dev/exp/paper-to-the-moon)

![Paper to the Moon](screenshot.webp)

## The idea

A sheet of paper is about 0.1 mm thick. Fold it once and it's 0.2 mm, twice and it's 0.4 mm. Every fold doubles it, so after *n* folds the stack is

```
thickness = 0.1 mm × 2ⁿ
```

That grows painfully slowly at first and then absurdly fast. 42 folds gets you 439,805 km, which is past the Moon (384,400 km away).

| Landmark      | Height / distance | Folds  |
| ------------- | ----------------- | ------ |
| A phone       | 8 mm              | 7      |
| You           | 1.7 m             | 15     |
| Qutub Minar   | 73 m              | 20     |
| Burj Khalifa  | 828 m             | 23     |
| Mount Everest | 8,849 m           | 27     |
| Edge of space | 100 km            | 30     |
| The ISS       | ~408 km           | 32     |
| **The Moon**  | **384,400 km**    | **42** |
| The Sun       | 150 million km    | 51     |

## How it's built

It's a single `index.html` with plain HTML, CSS and JavaScript. No frameworks, no build step.

- **The guess** is saved before you can see anything, so the reveal at 42 folds can tell you how far off you were.
- **The picture** is three bars standing on one ground line: the landmark you just passed, your paper, and the next landmark, all drawn to the same scale.
- **The scale problem:** the sizes go from 0.1 mm to 150 million km. The view is scaled to the next landmark, but never zooms out more than 8× the stack. Otherwise, right after the Moon, the Sun is 341× taller and your paper shrinks to a single pixel.
- **Milestones** stay as "?" until you reach them, so the list doesn't give the answer away.
- Light and dark themes, matching the rest of my site.

## Run it

Download `index.html` and open it in a browser. That's it.

## License

[MIT](LICENSE)
