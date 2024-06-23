<p align="right"><img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/notice.svg" /></p>

### Description

Checks all spec data for useless spaces.

### Problematic code

```specfile
%install
rm -rf %{buildroot}

%{make_install} PREFIX=%{buildroot}%{_prefix} ↵
```

### Correct code

```specfile
%install
rm -rf %{buildroot}

%{make_install} PREFIX=%{buildroot}%{_prefix}↵
```

### Rationale

Sometimes you can forget to remove spaces on the end of the lines.