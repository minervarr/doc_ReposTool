# doc_ReposTool: documentation repository

SPLIT LAYOUT. The original single repository (repos_tool) was split into three independent sibling repositories
without history. Old path -> new location:

- repos.py -> src_ReposTool/repos.py
- LEEME.tex, repos.json -> doc_ReposTool/ (this repository, same relative paths).
  repos.json is the USER'S MANIFEST (data, not code): repos.py takes it as an argument (`plan repos.json`, `apply repos.json`)
  and only uses the name "repos.json" as the default OUTPUT of `export`. So it is not needed by the program and lives here.
  Run the program from this folder, or pass the path: python3 ../src_ReposTool/repos.py plan repos.json
- probar_repos.py -> test_ReposTool/probar_repos.py (ctest test "probar_repos")

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Never put a token in this repository (it is read from GITHUB_TOKEN or ~/.config/minervarr/github_token).

Refactor 2026-12-26: src_ReposTool/ESSENCE.tex states that the whole program (repos.py) is the essential part (a developer front end with no separable reusable core); the C++ port proposal is recorded there and in doc_Minervarr/ROADMAP.tex. AGENTS.md should be converted to .tex later (rule: documentation is .tex).
