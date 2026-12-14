ATCS Operations Dashboard (concept demo)
Live: https://iamshrey10.github.io/atcs-dashboard

What it is
A one-page internal tool concept for ASU's Academic Transfer Credit Solutions office. It puts equivalency data quality, clean-up projects and pathway work in one view. All data is synthetic.

Problems it solves

Disconnected systems. Equivalencies live in both the Transfer Guide and DARS, and there's no single place to see what's missing or mismatched. The tracker checks every entry and labels it Complete, Incomplete or Inconsistent, with the exact reason.
Messy data sets before clean-up. Flagged entries are automatically grouped into clean-up projects, each with an owner, due date and progress bar.
No visibility on project work. A kanban board tracks pathway-development, course-evaluation and transfer-initiative work from Not started to Done.

How to use it

Summary cards at the top give the headline numbers in about 10 seconds. Click a card to jump to its section.
Encoding tracker: search, filter and sort the entries. Click a row to see a Transfer Guide vs DARS comparison and which checks failed.
Clean-up queue: expand a project and click "Mark resolved." The tracker and summary cards update instantly, and Undo is available.
Pathway board: drag cards between columns, or open a card to tick off tasks and change its status.

How it was built

One HTML file of plain HTML, CSS and JavaScript. No framework, no backend and no build step, so it runs anywhere.
Rule-based checking. Seven automated checks run on every entry: present in each system, same equivalent, same credit hours, quarter-hour and ECTS conversion, effective term set, and exam minimum score set.
Everything is connected. Resolving an item updates the data, and every section recalculates from it.
Works on desktop and phone, can be used with a keyboard, and has smooth animations.
Hosted free on GitHub Pages.
