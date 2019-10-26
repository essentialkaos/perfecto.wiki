### Description

Checks all spec data for useless spaces.

### Problematic code

```
%{make_install} PREFIX=%{buildroot}%{_prefix} ↵
```

### Correct code

```
%{make_install} PREFIX=%{buildroot}%{_prefix}↵
```

### Rationale

Sometimes you can forget to remove spaces on the end of the lines.