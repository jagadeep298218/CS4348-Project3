# CS4348 Project 3

This program stores unsigned 64-bit key and value pairs in a B-tree index on disk. Keys are unique. The program uses Python 3.7 or newer and only needs the standard library. Run the commands from the repository directory.

## Files

- `project3` contains the command-line program and the B-tree code.
- `devlog.md` records the development sessions and checks.
- `.git` contains the commit history.

## Example

Use filenames that do not already exist for the index and the extracted CSV.

```sh
./project3 create example.idx
./project3 insert example.idx 12 120
./project3 search example.idx 12
printf '30,300\n5,50\n' > example-input.csv
./project3 load example.idx example-input.csv
./project3 print example.idx
./project3 extract example.idx example-output.csv
```

Search prints `12,120`. Print and extract write the same pairs in key order.

```text
5,50
12,120
30,300
```

The input CSV takes one key and value per line with no header. If a row fails, load stops and keeps the pairs it already inserted. Create and extract refuse to overwrite existing files. Errors go to standard error and return a nonzero exit status.
