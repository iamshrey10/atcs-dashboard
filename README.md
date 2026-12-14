# ATCS Operations Dashboard (concept demo)

**Live demo:** https://iamshrey10.github.io/atcs-dashboard

A one-page internal tool concept for ASU's Academic Transfer Credit Solutions office. It puts equivalency data quality, clean-up projects and pathway work in one view.

> All data is synthetic. Institutions, staff names and equivalencies are fictional, and nothing connects to ASU systems.

## Problems it solves

- **Disconnected systems.** Equivalencies live in both the Transfer Guide and DARS, with no single place to see what's missing or mismatched. The tracker checks every entry and labels it Complete, Incomplete or Inconsistent, with the exact reason.
- **Messy data sets before clean-up.** Flagged entries are automatically grouped into clean-up projects, each with an owner, due date and progress bar.
- **No visibility on project work.** A kanban board tracks pathway-development, course-evaluation and transfer-initiative work from Not started to Done.

## How to use it

New visitors get a **1-minute guided tour**. You can restart it anytime with the **Take the tour** button at the top.

1. **Summary cards** at the top give the headline numbers in about 10 seconds. Click a card to jump to its section.
2. **Encoding tracker:** search, filter and sort entries. Click a row to see a Transfer Guide vs DARS comparison and which checks failed.
3. **Clean-up queue:** expand a project and click **Mark resolved**. The tracker and summary cards update instantly, and Undo is available.
4. **Pathway board:** drag cards between columns, or open a card to tick off tasks and change its status.
5. **Reset sample data** puts everything back to the starting state.

## How it was built

- **One HTML file** of plain HTML, CSS and JavaScript. No framework, no backend and no build step, so it runs anywhere.
- **Rule-based checks.** Seven automated checks run on every entry:
  - present in the Transfer Guide
  - present in DARS
  - same equivalent in both systems
  - same credit hours in both systems
  - quarter-hour and ECTS conversion applied
  - effective term set
  - exam minimum score set
- **Shared state.** Resolving an item updates the underlying record, and every section recalculates from it.
- **Responsive and accessible.** Works on desktop and phone, supports keyboard navigation, and uses smooth transitions.
- **Hosted free** on GitHub Pages.

## Author

Shreyas Revankar, M.S. Software Engineering, Arizona State University
Portfolio: https://shreyasrevankar.com/

