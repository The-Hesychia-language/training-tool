# hsy-train

Exercises to learn the [Hesychia](https://github.com/The-Hesychia-language/Hesychia) language, in the terminal. Each one is a small file, of one of two kinds:

- **FIX**: a program that does not build, or gives the wrong answer. The compiler's message, or the failing check, says where to look.
- **BUILD**: a problem to solve. The file states it and gives the function to complete; checks you do not see decide whether it is right.

## Install

Hesychia must be installed first ([its README](https://github.com/The-Hesychia-language/Hesychia#install) says how), in version 0.2.7 or later: run its `install.sh` again to update. The tool is written in Hesychia too: nothing else is needed.

```sh
git clone https://github.com/The-Hesychia-language/training-tool.git
cd training-tool
```

## Use

Run `hsy run` in the `training-tool` folder, and open the file it names in your editor. Each time you save, the exercise is checked again; once it passes, the screen shows `SUCCESS`, and Enter brings the next one (`q` quits).

```
Progress: [####>-------------------------------------------------------]  3/53
Current exercise: exercises/01_basics/04_fizzbuzz.hsy

h:hint / l:list / c:check all / x:reset / q:quit ?
```

| Key | What it does |
| --- | --- |
| `h` | A hint for the current exercise; again for the next hint, when there is one |
| `l` | The exercises, and which are done |
| `c` | Checks every exercise again: those that pass are done, the others are not |
| `x` | Puts the current exercise's file back as it was given (with `git checkout`) |
| `q` | Quits; progress is kept in `.progress` |

Stuck? `solutions/` holds one answer to each exercise.

## Chapters

| Chapter | What it covers |
| --- | --- |
| `01_basics` | Imports, variables, functions, conditions, conditional expressions (`a if c else b`), whole division |
| `02_collections` | Vectors, comprehensions, dicts, `dict` and `set` literals and loops, what a function changes in its parameters |
| `03_structs_enums` | Structs and methods, enums and `match`, `shared[T]`, defaults of fields |
| `04_errors` | `Optional`, `try` / `except`, `raise`, `while x is not None` |
| `05_manual` | The `manual` level: annotations, borrows, moves, nested patterns and guards, `take()` |
| `06_traits_generics` | Traits, bounds, `Show`, `@derive`, methods on enums, operators |
| `07_threads` | `spawn`, `parallel for` and atomics, channels, `mutex` and `with`, `select` |
| `08_stdlib` | `re` and raw texts, files, `json` (values and structs), `csv`, `args`, `url`, dates with `time`, `sql`, `Secret`, `U256` |
| `09_comptime_tests` | `comptime` functions and constants, `@test` and `hsy test` |

## Adding an exercise

An exercise is three files of the same name, such as `03_structs_enums/02_enums.hsy`; chapters and exercises come in the order of their names.

| File | Role |
| --- | --- |
| `exercises/<name>.hsy` | What the learner gets: a comment that teaches and states the task, and code to fix or complete |
| `solutions/<name>.hsy` | One answer |
| `checks/<name>.hsy` | `# hint:` lines; `# expect:` lines, the output `main` must write; `@test` functions, built together with the exercise and run by `hsy test` |

`hsy run -- verify` checks that every exercise fails as it is given and passes with its solution. `HSY` names another compiler than the `hsy` on the `PATH`.

## How the tool is made

The tool is the Hesychia project of this folder (`hesychia.toml`), its code in `src/`, one folder for each part of the work:

| Folder | Role |
| --- | --- |
| `src/main.hsy` | Reads the command: the exercises, `verify`, or the help |
| `src/exercises/` | Finds the exercises, in order, and reads their files |
| `src/progress/` | Keeps which exercises are done, in `.progress` |
| `src/checking/` | Builds an answer with its checks in `target/hsy-train/`, runs `hsy run` or `hsy test` there, and keeps from their messages what the learner should read |
| `src/screen/` | Draws the screen, the progress bar and the list, and reads the keys |
| `src/commands/` | Watches the current exercise, checks them all, resets one, verifies them for authors |
