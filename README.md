# Websites-For-Sale

I'm selling websites I've built. Each one below has a live demo you can try and a link to where you can buy it.

---

## Code Swap: convert code between languages with AI

**Try it live:** https://code-swap.pages.dev
**Buy it:** [Code Swap on SideProjectors](https://www.sideprojectors.com/project/121120/code-swap-convert-code-between-languages)

Code Swap is a free website that converts code between 18 programming languages with AI and then explains it line by line. It's built for students and anyone learning to code.

**What it does**
- Converts code between 18 languages (Python, JavaScript, TypeScript, Java, C, C++, C#, Go, Rust, Swift, Kotlin, Ruby, PHP, Lua, Dart, R, Scratch-style pseudocode and HTML/CSS/JS). It detects the starting language automatically.
- **Explain my code:** gives a line-by-line explanation of any code, so students learn *why* each line is there
- **Make it better:** asks the AI to speed up the code, add comments, fix bugs, make it easier to read or add error handling
- **Fix this error:** if code crashes, one click returns a fixed version with an explanation
- **Run it in the browser:** runs Python (including Pygame games), JavaScript and HTML/CSS/JS pages right on the site, with no setup
- **What changed:** shows exactly which lines were added and removed
- Import and export files, recent conversions, example code, light and dark mode, and a feedback button

**Under the hood**
- Plain HTML, CSS and JavaScript, so it's easy to host and change
- AI runs on Google Gemini through a Cloudflare Worker proxy. The API key is kept off the public site, and per-visitor and site-wide rate limits are built in.
- Hosted on Cloudflare Pages, with a private, cookie-free view counter and automated daily security checks

**Status:** pre-revenue. Free to use, with no ads or accounts. It fits well as an education or classroom tool.
