# grep

Search text and files from the command line.

## Quick reference
- Use `-n` for line numbers, `-i` for case-insensitive search, and `-r` recursively.
- Quote patterns; use code-aware search tools for structured source.

## Notes

```sh
grep -n "pattern" file.txt
grep -ri --include='*.php' "pattern" .
grep -E 'error|warning' app.log
grep -v '^#' config.conf
```

Use `-l` to list matching filenames and `-c` to count matches. Put `--` before filenames that may begin with a dash.

## Documentation
- [https://www.gnu.org/software/grep/manual/grep.html](https://www.gnu.org/software/grep/manual/grep.html)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

The grep command can search for a string or pattern in groups of files.

grep -> global regular expression print

grep [OPTION...] PATTERNS [FILE...]
grep [options] [word (or) pattern] [path(or)file]


Ex : grep -rin employees /var/www/html/laravel8.8/
     grep -rin  Host MyFiles/symfony3/ | less
     grep -r --include=*.php  "chaining" ./
     grep -r --include \*.php  "chaining" ./
     grep -r --include=<file-pattern> <string> <directory>


Options
-i, --ignore-case: Ignores case distinctions in patterns and input data.
-v, --invert-match: Selects the non-matching lines of the provided input pattern.
-n, --line-number: Prefix each line of the matching output with the line number in the input file.
-w: Find the exact matching word from the input file or string.
-c: Count the number of occurrences of the provided pattern.
-r: search in a path recursively
-l, --files-with-matches: Prints the file name that contains the provided matching pattern.
-L, --files-without-match: Prints the file name that does not contain the provided matching pattern.


php -m | grep pdo
php -m | grep PDO
php -m | grep -i pdo
php -m | head -5
php -m | tail -6
php -m | grep xml
php -m | grep -i  xml


ll | grep index.php
ll | grep *.log

ll | grep -c index.php
ll | grep -c  *.log

ls -la | head -5
ls -la -t | head -6

head -10 .bashrc
tail -10 .bashrc
