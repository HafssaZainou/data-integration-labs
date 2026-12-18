Write one entry per task: the date and the task, the tool and model, your prompt, what you accepted, changed or rejected, and how you checked it

---

| 17.11.2026 | Claude Sonnet 5.5 (Anthropic), KI:connect Mistral Small 4 | Claude explained the setup steps for KI:connect in VS Code, helped with errors (wrong model id, settings) and reviewed my `setup.md`. Mistral Small 4 was the agent I tested (read, create file, `git log`, plan mode, `AGENTS.md`). | I created the key, configured the endpoint, ran all tests myself, found the user-level setting that makes the agent ask, read the privacy statement, terms and notes, wrote `setup.md` and decided what goes in. |

---

## Lab 4

The AI usage log for Tasks 2 to 7 is in the pair repository: [co2-pipeline/AI_USAGE.md](https://github.com/HafssaZainou/co2-pipeline/blob/main/AI_USAGE.md).

---

## Lab 5

| 04.12.2026 | Claude Sonnet 5.5 (Anthropic) | Lab 5 Part A: Claude explained the setup (kernel, packages), how to inspect the page with DevTools and gave me templates with gaps for `get_page`, `find_n_pages`, `parse_page` and the assert checks. It also gave me the code for the `read_html` comparison, for saving the CSV and examples for the pandas questions (Task 5). | I filled in the gaps, ran everything myself and tested the cache (second run: 0 downloads). I checked the data against the website (3 rows), checked the empty cells and the page count (24) in the browser and wrote the Markdown notes and answers myself. I broke an assert on purpose to see it fail. |

| 05.12.2026 | Claude Sonnet 5.5 (Anthropic) | Lab 5 Part B: Claude explained the Network tab of the browser DevTools and gave me templates with gaps for `get_films` and for the pandas questions. It also gave me the code for combining the films into one DataFrame and saving the CSV, and pointed out that `raise_for_status()` and the session were missing in my first version. | I found the URL and the JSON fields myself, corrected the selector to `a.year-link`, replaced `requests.get` with `session.get`, filled in the gaps, ran everything myself and tested the cache (second run: 0 downloads). I checked the number `87` against the page heading and wrote the Markdown notes and answers myself. I restarted the kernel and ran all cells to find and fix an error. |

---

## Lab 8

| 18.12.2026 | Claude Opus 5.5 (Anthropic) | Task 8: drafted the join script with `validate` and `indicator`, the UF 5 notebook with `groupby()` and chart, and this README. The details are in the team log: [AI_USAGE.md](https://github.com/chaymaeloukili/data-integration-projekt/blob/main/AI_USAGE.md). | Ran everything myself, checked the match rate, the numbers and the chart, did all Git steps and the reviews. |
