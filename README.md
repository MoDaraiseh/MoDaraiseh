# Hi, I'm Mohammad

BEng Robotics & AI student at the University of Birmingham Dubai (graduating 2028), interested in AI agents and robotics.

I build practical tools in Python: path planners for mobile robots, terrain segmentation for rover navigation, permission-aware AI assistants, scrapers that track regulatory change, automated reports, and multi-agent AI workflows.

Contact: [LinkedIn](https://www.linkedin.com/in/mohammaddaraiseh/)

## Projects

| Project | What it does | Built with |
| --- | --- | --- |
| [astar-planner](https://github.com/MoDaraiseh/astar-planner) | A path-planning library for mobile robots: A*, Theta* and D* Lite on 2D and 3D occupancy grids, with robot-radius inflation, clearance costs and path smoothing. Includes a ROS 2 planner node and a C++ Nav2 plugin; CI runs Nav2 on a simulated TurtleBot3 that drives to a goal on its paths. Released as v0.2.0. | Python, NumPy, matplotlib, ROS 2, Nav2, C++ |
| [mars-terrain-seg](https://github.com/MoDaraiseh/mars-terrain-seg) | Semantic segmentation of NASA Curiosity rover navigation images into soil, bedrock, sand and big rock (JPL's AI4Mars dataset), projected through each image's own camera model onto a top-down traversability cost grid for astar-planner. The projection is checked against the rover's stereo range data. The SegFormer-B0 pipeline is tested on CPU; the full GPU training run hasn't been done yet. | Python, PyTorch, Hugging Face Transformers, NumPy |
| [permission-rag](https://github.com/MoDaraiseh/permission-rag) | A multi-tenant RAG compliance assistant that answers questions about Saudi law (Arabic and English) and fictional companies' private documents, with verified citations. Permissions are enforced inside Postgres (row-level security) and in the app before ranking, so unauthorised content never reaches the model; an adversarial test suite of 2,042 attacks in English and Arabic must report zero leaks. Includes a permission-scoped answer cache, Sonnet/Opus model routing and a cost dashboard. | Python, FastAPI, PostgreSQL, pgvector, Claude API, Docker |
| [mma-performance-coach](https://github.com/MoDaraiseh/mma-performance-coach) | A local training app for amateur MMA fighters. A guided assessment builds a 12-week training plan and a seven-day meal plan, tracks progress, and compares your measurements with source-referenced UFC fighter data. Release candidate, for local use. | FastAPI, React, TypeScript, SQLAlchemy, Docker |
| [saudi-law-tracker](https://github.com/MoDaraiseh/saudi-law-tracker) | Scrapers for six Saudi government sources (three return data at the moment; see the repo's status table). Converts Hijri dates, normalizes Arabic text, and reports only what is new on each run. | Python, httpx, selectolax, SQLite, Typer |
| [executive-council](https://github.com/MoDaraiseh/executive-council) | A multi-agent decision-support tool: five AI agents playing the CFO, COO, CMO, CTO and CHRO each assess a business decision from their own documents, and a CEO step combines their views into one decision, with a near-veto for compliance, legal and security risk. A jurisdiction gate in code decides when Saudi regulations are looked up, and a validation harness tests the whole flow. | Claude Code (subagents, hooks, slash command), Claude Opus and Haiku, Python, POSIX shell, GitHub Actions |
| [tvreport](https://github.com/MoDaraiseh/tvreport) | A twice-weekly US stock market report built from TradingView screener data and scored by documented rules. A GitHub Actions workflow builds it; email delivery starts once SMTP is configured. | Python, pandas, Jinja2, GitHub Actions |
| [pyprojects](https://github.com/MoDaraiseh/pyprojects) | Five small, self-contained projects: a file organizer, a book scraper, a budget tracker, a movie recommender and a Flask URL shortener. | Python, Flask, NumPy, Beautiful Soup |

## Tools

Python · TypeScript · C++ · ROS 2 · Nav2 · PyTorch · Hugging Face Transformers · NumPy · React · FastAPI · SQLAlchemy · PostgreSQL · pgvector · SQLite · Docker · pytest · ruff · mypy · GitHub Actions · Claude Code · Claude API
