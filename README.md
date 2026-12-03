# Year 11 Mathematics Advanced Holiday Preparation

A Quarto website for Year 10 students preparing for the start of Year 11 Mathematics Advanced. Short, independent revision lessons will combine explanations, checks and worked examples with focused Year 10 textbook practice.

The program page links to five unit pages containing the approved 20-lesson sequence. Lesson 1 on integer index laws includes independent checks and a textbook allocation centred on Exercise 3B Q6. Lesson 2 covers fractional indices and uses Exercise 3D. Lesson 3 revisits single brackets, teaches FOIL and the two special products, and uses Exercise 5A. Lesson 4 covers factorising fully, including perfect-square trinomials, with Exercises 5B and 5D. Lesson 5 uses signed factor lists and PSF to factorise monic quadratics, with Exercise 5D practice. Lesson 6 uses PSF and grouping for non-monic quadratics, with an unaided check and mixed Exercise 5E practice. Lessons 7 and 8 revisit factorisation, then simplify, multiply and divide algebraic fractions with original restrictions and practice from Exercises 5C and 5D. Lesson 10 solves linear equations with brackets and unknowns on both sides, compares expanding with dividing every term first, and uses Exercise 1B. Lesson 11 clears numerical denominators in linear equations, with Exercises 1B and 1D. Lesson 12 solves quadratics by factorisation using the null factor law, keeps zero and repeated roots, and uses Exercise 5G. Lesson 13 models dimensions, integer relationships and height–time problems with quadratics, interprets valid roots, and uses Exercise 5H. Lesson 14 completes the square in monic quadratics, explains the identical brackets, preserves each expression by adding and subtracting the same amount, and includes adapted Exercise 5F practice with revealable worked answers. Lesson 15 solves quadratics by completing the square, recovers both roots, handles non-monic equations by dividing every term, and uses Exercise 5I. Lesson 16 uses the quadratic formula with differently coloured signed coefficients, gives exact and approximate roots, and uses Exercise 5J with extra decimal and application checks. Lesson 17 checks the discriminant first, reuses its value in the quadratic formula when real solutions exist, and finishes the quadratics unit with Exercise 5J and a reflection. Lesson 9 finishes Unit 2 with common denominators, subtraction and cancellation, followed by Exercises 1D and 5D. Lesson 18 solves simultaneous linear equations by substitution, emphasises isolating a whole variable before replacing it with a bracketed expression, checks the ordered pair in both original equations, and uses Exercise 1I. Lesson 19 uses stacked equations for elimination and Exercise 1J. Lesson 20 uses graphs and the discriminant before finding intersection coordinates, then finishes Unit 5 with Exercise 7G and a reflection. See [AGENTS.md](AGENTS.md) for the authoring requirements.

## Preview and render

Install the Quarto version recorded in [.quarto-version](.quarto-version) from the [official Quarto releases](https://github.com/quarto-dev/quarto-cli/releases). GitHub Actions reads the same version file.

From the repository root:

```sh
quarto --version
quarto preview
```

Build the complete website with:

```sh
quarto render
```

Output is written to `_site/`. Generated output and the `.quarto/` cache are excluded from version control. No R, Python or student accounts are required for the current static pages.

## Publishing to GitHub Pages

The [Build and publish Quarto workflow](.github/workflows/publish-quarto.yml) renders the website on every push to `main` and on pull requests. **These runs validate the build without deploying it.** Publishing is manual, as specified in AGENTS.md.

### One-time repository setup

The repository owner should:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Check **Settings → Actions → General** allows the actions used by the workflow (`actions/*` and `quarto-dev/quarto-actions`).

The workflow declares the GitHub Pages and OpenID Connect permissions it needs. It uses GitHub's built-in token; no personal access token or additional repository secret is needed. Any environment protection rules on `github-pages` still apply.

### Publish a version

1. Commit approved source changes to `main`.
2. Open **Actions → Build and publish Quarto**.
3. Click **Run workflow**, select **main**, and click **Run workflow** again.
4. Wait for both **Render website** and **Publish to GitHub Pages** to succeed.
5. Open the site URL displayed by the deployment.

The expected address after the first successful deployment is:

https://katylatkinson-kms.github.io/11-Maths-Advanced-Prep/

A successful build alone does not mean the live website has been updated. The publishing job runs only for a manual workflow run on `main`. There is no `gh-pages` branch or `quarto publish gh-pages` step in this publishing process.

## Source organisation

| Path | Purpose |
| --- | --- |
| `_quarto.yml` | Website configuration, navigation and render scope |
| `index.qmd` | Holiday program homepage with instructions, five units and My reflections. Former landing page addresses redirect here. |
| `courses/year-11-advanced/holiday-preparation/lessons/_metadata.yml` | Reveal.js defaults scoped to lessons |
| `assets/styles.css` | Shared webpage styling |
| `assets/lesson.css` | Slide typography, maths and touch controls |
| `assets/lesson-controls.html` | Local answer-check and reset behaviour |
| `.quarto-version` | Quarto version used locally and in GitHub Actions |
| `.github/workflows/publish-quarto.yml` | Build checks and manual publishing |

## Adding or editing lessons

Propose the lesson sequence and obtain approval before creating lesson content. Keep course and program pages as ordinary HTML pages; use Reveal.js only for lessons.

For Lesson 1, edit the numbered slide fragments in `courses/year-11-advanced/holiday-preparation/lessons/lesson-1/`. The final fragment contains the core and optional textbook allocations. Maths uses native MathML. Use cumulative Reveal.js fragments for the annotated steps, followed by a matching paper question in the adjacent column. Use LaTeX fractions for all mathematical quotients. The check buttons show feedback for the selected answer.

Create each lesson master at `courses/year-11-advanced/holiday-preparation/lessons/lesson-N.qmd`. Store its slides at `courses/year-11-advanced/holiday-preparation/lessons/lesson-N/_*.qmd`, then include them in order:

```qmd
---
title: "Lesson title"
order: 1
format: revealjs
---

{{< include lesson-1/_01-goal.qmd >}}

{{< include lesson-1/_02-recall.qmd >}}
```

The project renders all `.qmd` pages and lesson masters while excluding underscore-prefixed slide fragments from standalone rendering. Update the lesson link and planned label on its page in holiday-preparation/units/. The final lesson in each unit should link to that unit page at #reflection. The unit pages include _reflect.qmd and store reflections separately in the current browser. Include Previous, Next and Return to program controls in lessons as appropriate, and verify paths relative to each lesson master.

Render the whole site before committing. Check navigation, laptop and tablet layouts, mathematical working, answer reveals and verified textbook references for every new lesson. Commit and push approved source changes directly to `main`; run the publishing workflow when publication is requested.
