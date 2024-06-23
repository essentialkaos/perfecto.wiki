<p align="right"><img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/warning.svg" /> <img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/error.svg" /> <img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/critical.svg" /></p>

### Description

Generic check from [`rpmlint`](https://github.com/rpm-software-management/rpmlint).

### Rationale

Using this ID you can ignore all `rpmlint` alerts using `-I`/`--ignore` option:

```bash
perfecto -I PF2,PF12,LNT0 myapp.spec
```