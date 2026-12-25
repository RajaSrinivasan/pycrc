# Plan: a terminal prompter for pycrcada

Status: design only. Nothing is implemented.

Raja asked on Dec 24, 2026: "Next project is for pycrc in github. come up with a prompter perhaps using ncurses binding from alire crate for all the parameters before generating output packages in Ada". He reviewed the proposed design the same evening and said: "plan is good. write it up please". On Dec 25, 2026 he left review comments on the plan pull request and asked that they be addressed. This revision does that.

## 1. Goal

Add an interactive terminal form to the Ada port of pycrc. The form asks for every parameter that affects the generated Ada packages. When the user confirms, the program generates those packages.

The Ada executable is renamed from `pycrc` to `pycrcada`. Running `pycrcada` with no command arguments opens the form. There is no `--prompt` option.

Command-line options that are given keep working as they do now. The prompter is the way to fill in the same settings when no arguments are given.

## 2. Starting point

- Repository: https://github.com/RajaSrinivasan/pycrc, branch `main`.
- The Ada port is an Alire crate at the repository root. Its sources are in `ada/src`, and its tests are in `ada/tests`.
- The crate currently builds the executable `pycrc` from `ada/src/pycrc-main.adb`, plus `pycrc_self_check`.
- `PyCRC.Options.Parse` reads the command line into an `Options.Settings` record.
- `PyCRC.Codegen.Generate` writes one piece of Ada source per call. `--generate` chooses the piece: `ads` (spec), `adb` (body), `main` (driver), or `table`.
- For a table-driven algorithm, the generated body already contains the lookup table as an initialized constant, `Table : constant array (...) of CRC_Type := [...]`. `--generate table` writes that aggregate on its own. It is Ada source, not a separate data file that the body reads.
- Without `-o`, the generated source goes to standard output. With `-o FILE`, it is written to that one file.
- `PyCRC.Models` holds the named models, from `crc-5` through `crc-64-xz`, and can list them and look one up.
- With no arguments, the current program does not open a form. It tries the default check of the string `123456789`, and stops if the CRC parameters are missing.
- CI is `.github/workflows/ada.yml`: it builds with Alire, compares results with the Python version, compiles the generated Ada, and proves each unit with GNATprove. It does not upload artifacts today.

## 3. Command

```
pycrcada
```

- The main executable is renamed from `pycrc` to `pycrcada`, in `pycrc.gpr`, in the `executables` list in `alire.toml`, and in the help and README text that name the program. `pycrc_self_check` keeps its name.
- `pycrcada` with no command arguments opens the form.
- There is no `--prompt` option.
- Any command-line arguments keep the current behavior: checks and `--generate` work as they do now, and they do not open the form.
- If `pycrcada` is run with no arguments and standard input or standard output is not a terminal, it prints an error and exits with a non-zero status, instead of waiting for input that cannot come. This replaces the current no-argument behavior, which tries the default string check.

## 4. Library

The form uses `ncursesada`, the Ada binding to ncurses in the Alire index (version 6.5). It uses the ncurses form library for editable fields and the ncurses menu library for lists of choices.

`ncursesada` is added as a dependency in `alire.toml`. It needs the ncurses library installed on the system, so CI installs it.

The prompter is a new package, `PyCRC.Prompter`, in `ada/src`. Like `PyCRC.Options` and `PyCRC.Codegen`, it is outside the SPARK subset.

## 5. Parameters on the form

The form covers every option that changes the generated Ada:

| Field | Command-line option | Choices or format |
| --- | --- | --- |
| Model | `--model` | One of the named models, or custom |
| Width | `--width` | Decimal number |
| Polynomial | `--poly` | Hexadecimal |
| Reflect input | `--reflect-in` | True or false |
| Initial value | `--xor-in` | Hexadecimal |
| Reflect output | `--reflect-out` | True or false |
| Final XOR | `--xor-out` | Hexadecimal |
| Algorithm | `--algorithm` | bit-by-bit, bit-by-bit-fast, table-driven, or all |
| Table index width | `--table-idx-width` | 1, 2, 4, or 8 |
| Package name | `--symbol-prefix` | Ada identifier, default `CRC` |
| Extra `with` units | `--include-file` | Zero or more unit names |
| Force polynomial | `--force-poly` | Yes or no |
| Output directory | (new for the prompter) | Directory, default the current directory |
| Files to write | `--generate` | Any of spec, body, and driver |

The check options (`--check-string`, `--check-hexstring`, `--check-file`) are not on the form, because the prompter is for generating packages. The C-only options that the Ada port accepts and ignores (`--crc-type`, `--std`, `--slice-by`) are not on the form either.

There is no separate table file to choose. When the algorithm is table-driven, the lookup table is an initialized constant in the generated `.adb` body.

## 6. Flow

1. The form opens with the defaults.
2. The user picks a model from the list. The width, polynomial, reflect, and XOR fields fill in from that model.
3. If the user edits one of those fields, the model changes to custom.
4. Each field is checked when the user leaves it, with the same rules the command line uses. A bad value is shown next to the field, and the form does not move on until it is fixed.
5. A summary screen shows the parameters, the equivalent `pycrcada` command lines, and the files that will be written.
6. On the summary screen the user confirms, goes back to the form, or cancels. Cancelling writes nothing.
7. After confirmation, `pycrcada` writes the selected files and prints their paths.

Keys: arrow keys or Tab move between fields, Enter selects, and Esc or `q` cancels. The bottom line of each screen shows the keys that work there.

## 7. Generating the files

The command line writes one piece of source per run. The prompter can write several, so it calls `PyCRC.Codegen.Generate` once for each selected file, with the same `Settings` and a different `Generate` kind and output file.

Proposed file names in the output directory, based on the package name in lower case:

| File | Name |
| --- | --- |
| Spec | `<package>.ads` |
| Body | `<package>.adb` |
| Driver | `<package>_main.adb` |

The prompter does not write a table text file. For a table-driven algorithm, the body already declares the lookup table as an initialized constant. If any generated code still expected the table in an external file, that table becomes an initialized variable in the body instead. The form has no choice for writing a table file.

If a file already exists, the summary screen says so, and the prompter asks before overwriting it.

The prompter only collects settings. Generation stays in `PyCRC.Codegen`, so a package generated from the form is identical to the same package generated from the command line, apart from the "Generated on" timestamp in the banner.

## 8. Tests

- A test script runs `pycrcada` with no arguments under a pseudo-terminal and sends scripted keystrokes.
- For several models and algorithms, it generates files through the form and compares them with the files generated by the equivalent command line, ignoring the timestamp line. The comparison covers the spec, the body, and the driver. A table-driven body is checked to contain the initialized table.
- It checks that a bad field value is reported and not accepted, that cancelling writes nothing, and that `pycrcada` with no arguments and no terminal exits with an error.
- It checks that command-line arguments still do what they do now, and that the built program is named `pycrcada`.
- The existing checks still run: comparison with Python, compilation of generated Ada, and GNATprove.

## 9. CI

- Add the prompter tests to `.github/workflows/ada.yml`, and install the ncurses library there.
- Save the test logs and the generated files as artifacts, always, including when a step fails.
- Do not change `.github/workflows/github-actions.yml` unless needed.

## 10. Documentation

Update `README.md` with the name `pycrcada`, with running it with no arguments to open the form, the keys, the screens, and the file names the prompter writes.

## 11. Phases

1. Rename the main executable to `pycrcada`. Add the `ncursesada` dependency, and make `pycrcada` with no arguments open and close a screen.
2. Build the form with all fields, model selection, and field checks.
3. Add the summary screen, confirmation, and writing of the selected files, with the table kept as an initialized constant in the body.
4. Add the tests, CI artifacts, and documentation.

## 12. Decisions from the review

1. Do not add `--prompt`. Running `pycrcada` with no command arguments opens the form.
2. Rename the main executable from `pycrc` to `pycrcada`.
3. Do not write a table text file. The table is an initialized constant in the `.adb` body.
4. Ask before overwriting an existing file. Raja answered yes.
5. The file names in section 7 are still a proposal. The review did not comment on them.
