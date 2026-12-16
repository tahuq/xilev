# xilev design notes

These design notes explain why xilev keeps its unc path report sorted, small and free of runtime dependencies.

Goal: unc path for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Reserved names like CON and NUL cannot be files on Windows, so this case is handled explicitly.
