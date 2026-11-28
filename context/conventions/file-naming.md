# File and folder naming

Use these conventions for portability across macOS, Windows, Linux, shells, and common cloud storage tools.

## Rules

- Use lowercase consistently. Some systems treat names as case-insensitive while Linux can distinguish names that differ only by case.
- Use `kebab-case` for project folders and ordinary document or asset filenames: `weather-dashboard`, `meeting-notes.md`.
- Use `snake_case` where a language or tool expects it, such as Python importable modules: `weather_dashboard.py`.
- Begin date-based files with `YYYY-MM-DD`, for example `2026-11-27-meeting-notes.md`, so they sort chronologically.
- Avoid `/`, `\\`, `:`, `*`, `?`, `\"`, `<`, `>`, `|`, trailing spaces, and trailing periods.
- Start a name with `.` only for intentionally hidden Unix-style files such as `.gitignore`.

## Choosing a name

Prefer a brief descriptive name. Add a date when the date helps identify, order, or retain a record. Avoid encoding temporary status in a filename when a project tracker, document title, or folder can express it more clearly.

## Examples

| Use | Example |
| --- | --- |
| Git repository | `~/projects/bun-space` |
| Meeting note | `2026-11-27-platform-planning.md` |
| General reference | `spring-boot-testing-guide.pdf` |
| Python module | `weather_dashboard.py` |
