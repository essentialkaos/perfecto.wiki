List of all supported _perfecto_ checks:

* [`PF1`](https://kaos.sh/perfecto/w/PF1) Checks all spec data for useless spaces;
* [`PF2`](https://kaos.sh/perfecto/w/PF2) Checks descriptions and changelog for lines longer than 80 symbols;
* [`PF3`](https://kaos.sh/perfecto/w/PF3) Checks release tag for using `%{?dist}` macro;
* [`PF4`](https://kaos.sh/perfecto/w/PF4) Checks all scriptlets for using paths instead of macroses;
* [`PF5`](https://kaos.sh/perfecto/w/PF5) Checks `build`, `install` and `clean` scriptlets for using variables instead of macroses;
* [`PF6`](https://kaos.sh/perfecto/w/PF6) Checks all scriptlets for dissimilar redirect to `/dev/null`;
* [`PF7`](https://kaos.sh/perfecto/w/PF7) Checks changelog for misformatted records;
* [`PF8`](https://kaos.sh/perfecto/w/PF8) Checks `build`, `install` and `check` scriptlets for using `make` which can be simplified;
* [`PF9`](https://kaos.sh/perfecto/w/PF9) Checks header for required tags;
* [`PF10`](https://kaos.sh/perfecto/w/PF10) Checks all spec data for an unescaped percentage symbol;
* [`PF11`](https://kaos.sh/perfecto/w/PF11) Checks position of `%global` and `%define` keywords;
* [`PF12`](https://kaos.sh/perfecto/w/PF12) Checks the length of separator comments;
* [`PF13`](https://kaos.sh/perfecto/w/PF13) Checks `files` section for `%defattr`;
* [`PF14`](https://kaos.sh/perfecto/w/PF14) Checks all spec data for useless binaries macroses;
* [`PF15`](https://kaos.sh/perfecto/w/PF15) Checks all spec data for empty sections;
* [`PF16`](https://kaos.sh/perfecto/w/PF16) Checks `files` section for indentations;
* [`PF17`](https://kaos.sh/perfecto/w/PF17) Checks `setup` section options;
* [`PF18`](https://kaos.sh/perfecto/w/PF18) Checks all spec data for empty lines at the end;
* [`PF19`](https://kaos.sh/perfecto/w/PF19) Checks bash loops formatting;
* [`PF20`](https://kaos.sh/perfecto/w/PF20) Checks sources URLs for HTTPS support;
* [`PF21`](https://kaos.sh/perfecto/w/PF21) Checks `%check` scriptlet for using `%{_without_check}` and `%{_with_check}` macroses;
* [`PF22`](https://kaos.sh/perfecto/w/PF22) Checks for single equals symbol in `%if` clause;
* [`PF23`](https://kaos.sh/perfecto/w/PF23) Checks for useless slash between `%{buildroot}` and path macro;
* [`PF24`](https://kaos.sh/perfecto/w/PF24) Checks for empty evaluated shell `if` clauses;
* [`PF25`](https://kaos.sh/perfecto/w/PF25) Checks for a useless period (_full stop_) at the end of the package summary;
* [`PF26`](https://kaos.sh/perfecto/w/PF26) Checks for `chmod` and `chown` commands usage in scriptlets;
* [`PF27`](https://kaos.sh/perfecto/w/PF27) Checks for unclosed `if` conditions in scriptlets.
* [`PF28`](https://kaos.sh/perfecto/w/PF28) Checks length of summary tag.
* [`LNT0`](https://kaos.sh/perfecto/w/LNT0) Generic check from [`rpmlint`](https://github.com/rpm-software-management/rpmlint)

---- 

▲ _If you want to ignore alert use [directives or CLI options](https://kaos.sh/perfecto/w/Ignoring-alerts)._