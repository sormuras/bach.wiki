# Snippets

This page collects ideas, fragments, scratches, and other raw material.

## Scripts, Programs, Tools

- `jshell https://github.com/sormuras/bach/raw/main/boot` loads `bach`, `bach.bat`, `bach.java` into a local directory
- `bach` (`bach.bat` on Windows) calls `bach.java`, a single-file source-code program
- `bach.java` launches module `com.github.sormuras.bach`
- `com.github.sormuras.bach` delegates to `build`, your single-module source-code program providing either a project descriptor or a full-flegded build program
