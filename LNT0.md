### Description

Generic check from [`rpmlint`](https://github.com/rpm-software-management/rpmlint).

### Rationale

Using this ID you can ignore all `rpmlint` alerts using `-I`/`--ignore` option:

```bash
perfecto -I PF2,PF12,LNT0 myapp.spec
```

![warning](https://gh.kaos.st/l/warning.svg) ![error](https://gh.kaos.st/l/error.svg)