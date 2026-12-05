# BrewBox Landing Page (Tailwind CSS)

The same BrewBox landing page from Project 2, rebuilt with Tailwind CSS. The design is identical, but the layout and styling come from utility classes in the HTML instead of a separate stylesheet.

**Live demo:** https://alomgir-hossain.github.io/day-03-landing-tailwind/

**Code:** https://github.com/alomgir-hossain/day-03-landing-tailwind

![Light mode](screenshots/light.png)
![Dark mode](screenshots/dark.png)

## Features
- Mobile-first responsive layout using Tailwind breakpoints
- CSS Grid for the features and pricing cards (`md:grid-cols-3`)
- Automatic dark mode with the `dark:` variant
- Custom brand colors defined with `@theme`
- Hover and transition effects on links, buttons, and cards
- Hero fade-in animation with reduced-motion support

## Run it locally
1. Clone the repository and open the folder.
2. Install the packages:

```bash
npm install
```

3. Start the Tailwind builder:

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch
```

4. Open `index.html` in your browser.

## Project structure
```
day-03-landing-tailwind/
├── index.html
├── src/
│   └── input.css
├── dist/
│   └── output.css
├── screenshots/
│   ├── light.png
│   └── dark.png
└── package.json
```

## Tailwind vs plain CSS
Compared with Project 2, which used plain CSS:
- What I liked: (write one honest line)
- What annoyed me: (write one honest line)
- Which was faster for me: (write one honest line)

## Challenges and fixes

**1. Tailwind build error: "Invalid custom property"**
- Problem: the builder failed with a CssSyntaxError in `src/input.css`.
- Fix: I simplified `@theme` to only the brand colors, retyped the lines by hand, and moved the animation keyframes out of the theme block.
- Lesson: when a build fails, reduce the file to the smallest working version, then add things back one at a time.

**2. Hero animation did not run**
- Problem: `grep` showed the `@keyframes` rule in `dist/output.css`, but no class using it, so nothing was animated.
- Fix: I used an arbitrary value class, `animate-[fade-up_0.8s_ease-out]`, with `@keyframes` defined outside `@theme`.
- Lesson: checking the built CSS file with `grep` shows whether Tailwind generated a class, which makes debugging faster.

## What I learned
- Utility-first styling
- Responsive prefixes like `md:`
- Dark mode with `dark:`
- Custom theme values with `@theme`
- Setting up and running the Tailwind CLI
- Debugging a build step

## Built with
HTML, Tailwind CSS v4