# PR_review — wieloagentowy review PR-ów TypeScript w Claude Code

Pakiet zawiera:

- skill `.claude/skills/pr-review/SKILL.md`, uruchamiany komendą `/pr-review`,
- sub-skill `.claude/skills/local-review/SKILL.md`, uruchamiany komendą `/local-review`, do review zmian bez PR-a,
- wyspecjalizowane subagenty w `.claude/agents/`,
- cztery tryby: `review`, `re-review`, `self-review`, `address-feedback`,
- izolowane worktree dla zwykłego review, aby nie przełączać aktualnej gałęzi,
- obsługę GitHub CLI (`gh`), ticketów z GitHub Issues oraz opcjonalnych integracji Jira/Linear przez MCP,
- filtrowanie plików za pomocą instrukcji użytkownika,
- wspólną klasyfikację findingsów i możliwość opublikowania review na GitHubie.

## Dlaczego komenda to `/pr-review`, a nie `/PR_review`?

Format Agent Skills wymaga nazwy zapisanej małymi literami, cyframi i myślnikami. Dlatego techniczna nazwa skillu to `pr-review`, natomiast nazwa pakietu i nagłówek workflow pozostają `PR_review`.

## Instalacja w jednym repozytorium

Skopiuj katalog `.claude` z tego pakietu do głównego katalogu repozytorium:

```text
repo/
├── .claude/
│   ├── agents/
│   └── skills/
│       ├── pr-review/
│       │   └── SKILL.md
│       └── local-review/
│           └── SKILL.md
├── package.json
└── ...
```

Po dodaniu lub zmianie plików agentów uruchom ponownie sesję Claude Code. Zmiany samego `SKILL.md` są wykrywane na żywo, jeżeli katalog skills istniał podczas startu sesji.

## Instalacja globalna

Skopiuj:

- `.claude/skills/pr-review` do `~/.claude/skills/pr-review`,
- `.claude/skills/local-review` do `~/.claude/skills/local-review`,
- pliki z `.claude/agents/` do `~/.claude/agents/`.

W Windows `~/.claude` odpowiada zwykle `%USERPROFILE%\.claude`.

## Wymagania

- Claude Code,
- Git,
- repozytorium z kodem TypeScript.

Dodatkowo dla `/pr-review`:

- GitHub CLI `gh` zalogowane przez `gh auth login`,
- dostęp do PR-a.

`/local-review` wymaga tylko Claude Code i Git; nie korzysta z GitHuba.

Integracja z Jira lub Linear nie jest obowiązkowa. Gdy nie ma dostępnego MCP/CLI, workflow używa opisu PR-a i ewentualnie podpiętego GitHub Issue, wyraźnie oznaczając brak pełnego ticketu.

## Użycie

```text
/pr-review <PR>
/pr-review review <PR>
/pr-review re-review <PR>
/pr-review self-review <PR>
/pr-review address-feedback <PR>
/local-review
/local-review staged
/local-review unstaged
/local-review last-commit
/local-review range origin/main...HEAD
```

Przykłady:

```text
/pr-review 123
/pr-review review https://github.com/acme/app/pull/123
/pr-review re-review 123 verify that all previous comments were addressed
/pr-review 123 exclude dist, generated clients and snapshot files
/pr-review 123 focus on authentication, API compatibility and React rendering
/pr-review self-review 123 run only targeted tests, do not update snapshots automatically
/pr-review address-feedback 123 do not push until all type checks pass
/local-review
/local-review staged focus on authentication and error handling
/local-review unstaged exclude generated clients and snapshots
/local-review last-commit
/local-review range origin/main...HEAD focus on API compatibility
```

## Lokalny review bez PR-a

Komenda `/local-review` wykorzystuje tych samych agentów TypeScript, ale nie wymaga GitHub CLI ani numeru PR-a. Nie edytuje, nie stage’uje, nie resetuje ani nie commituje plików.

Obsługiwane zakresy:

- `working-tree` — domyślnie: staged, unstaged i nowe nieśledzone pliki względem `HEAD`,
- `staged` — tylko zmiany dodane do indeksu,
- `unstaged` — tracked unstaged oraz nowe nieśledzone pliki,
- `last-commit` — ostatni lokalny commit,
- `range <zakres>` — dowolny zakres Git, np. `origin/main...HEAD` albo `HEAD~3..HEAD`.

Przykład przed commitem:

```text
/local-review staged
```

Przykład przed utworzeniem PR-a:

```text
/local-review range origin/main...HEAD
```

Raport kończy się lokalnym werdyktem `CHANGES_RECOMMENDED`, `LOOKS_GOOD_WITH_NOTES` albo `LOOKS_GOOD`. Nic nie jest publikowane na GitHubie.

## Tryby

### `review`

Tworzy izolowane worktree, zbiera diff i kontekst, uruchamia agentów równolegle, scala wyniki i pyta przed opublikowaniem review.

### `re-review`

Dodatkowo pobiera wcześniejsze review, komentarze inline i komentarze w dyskusji. Priorytetem jest sprawdzenie, czy poprzedni feedback został naprawiony.

### `self-review`

Przełącza lokalne repozytorium na branch PR-a, wykonuje pełne review, poprawia zaakceptowane problemy, uruchamia odpowiednie testy, commit, push i sprawdza CI.

### `address-feedback`

Analizuje istniejące komentarze reviewerów, bada wzorce w codebase, poprawia zaakceptowany feedback, odpowiada na komentarze i prosi o ponowne review.

## Agenci

- `ts-context-researcher` — historia, architektura i lokalne konwencje,
- `ts-correctness-reviewer` — błędy runtime, typy, async, API contracts,
- `ts-architecture-reviewer` — granice modułów, React/Node patterns i utrzymywalność,
- `ts-security-reviewer` — auth, injection, XSS, SSRF, sekrety i walidacja,
- `ts-performance-reviewer` — złożoność, renderowanie, pamięć, concurrency i bundle,
- `ts-test-reviewer` — pokrycie, flaky tests, mocki i edge cases,
- `ticket-delivery-reviewer` — zgodność implementacji z wymaganiami,
- `ts-feedback-auditor` — klasyfikacja i status wcześniejszych komentarzy,
- `ts-pattern-finder` — poszukiwanie właściwego sposobu naprawy w istniejącym kodzie.

## Ważne zachowanie bezpieczeństwa

Workflow nie usuwa ani nie stashuje lokalnych zmian. Tryby modyfikujące kod wymagają czystego working tree. Push, publikacja review i odpowiedzi na GitHubie przechodzą przez standardowe uprawnienia Claude Code.
