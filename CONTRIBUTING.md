# Collaborating on BioCool AI

1. The repository owner invites teammates via Settings → Collaborators (or Collaborators and teams), using their GitHub usernames.
2. Clone the repository, then create a branch from `main` for your workstream.
3. Edit your files, commit changes and push your branch. Open a pull request into `main` for team review.
4. Keep the final team specification in `docs/team-readme.md` authoritative. Coordinate changes to shared assumptions with all four owners before merging.

## Suggested files

- Research: `docs/research.md`
- Hardware: `docs/hardware.md` and `docs/diagrams/`
- Software: `index.html` and `docs/demo-guide.txt`
- Presentation: `docs/presentation/`

## Review checklist

- Nominal demo uses 5 MW load, 3 MGD, 18 °C supply, 9 °C rise, 2 MW heating demand and COP 4.
- Verify heat transport, backup duty, heat pump electricity, useful heat and residual heat separately.
- Run normal, low-flow and low-digester-demand scenarios after software changes.
- Label all estimates as modeled, not field measurements. Keep AI as proposed unless implementation is actually trained and evaluated.
- Do not commit API keys, personal information or credentials.
