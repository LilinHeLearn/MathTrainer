# Training materials

Each file in this folder is one **pack** of problems. Every pack shows up in the app (**More → 🌐 Materials on your website**) on every device that opens the site.

## Adding a pack

1. Put the file in the folder for its category: `general`, `mathcounts`, `amc8`, `amc10`, `amc12` or `aops`.
2. Add a line for it in `index.json`:

   ```json
   {"name": "Counting drills", "level": "MATHCOUNTS", "file": "mathcounts/counting-drills.txt", "description": "20 problems", "updated": "2027-01-15"}
   ```

   `level` is one of: General, MATHCOUNTS, AMC 8, AMC 10, AMC 12, AoPS.
3. Commit. In the app, tap **Load** (or **Load all new & updated**).

To change a pack later, edit its file and change its `updated` date in `index.json`. The app then shows **Update** for that pack.

## Text format (.txt)

```
Level: AMC 8
Topic: Geometry

Q1: What is the area of a square with perimeter 20?
(A) 16
(B) 20
(C) 25
(D) 36
(E) 40
Answer: C
Solution: The side is 20/4 = 5, so the area is 25.

Q2: What is 15% of 80?
Answer: 12
```

- `Level:` and `Topic:` apply to all problems after them.
- Problems with `(A)`–`(E)` lines are multiple choice, and their answer is a letter. Problems without choices take a typed answer, for example `3/4`, `2√3` or `16π`.
- Math can be written in LaTeX between `$…$`.
- `Diagram: https://…` adds a link to a figure.

## JSON format (.json)

See `amc8/practice-set-1.json`: an object with `level` and a `problems` list. Each problem has `q`, `answer`, and optionally `choices`, `solution`, `topic` and `diagram`.

## Copyright

This site is public. Only put materials here that you wrote yourself or that are free to share. Copyrighted books and contest PDFs, such as AMC or MATHCOUNTS tests, should be imported on each device instead (**More → 📦 Training materials** or the **Past tests library**). Imported packs stay private in that device's browser.
