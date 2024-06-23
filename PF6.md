<p align="right"><img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/notice.svg" /></p>

### Description

Checks all scriptlets for dissimilar redirect to `/dev/null`.

### Problematic code
```specfile
rm -f %{buildroot}%{_usr}/file >/dev/null 2>&1 || :
```
```specfile
rm -f %{buildroot}%{_usr}/file 2>&1 >/dev/null
```
```specfile
rm -f %{buildroot}%{_usr}/file >/dev/null  2>/dev/null
```
```specfile
rm -f %{buildroot}%{_usr}/file 2>/dev/null >/dev/null || exit 0
```

### Correct code
```specfile
rm -f %{buildroot}%{_usr}/file &>/dev/null || :
```

### Rationale

There are too many ways to redirect output to `/dev/null`. We recommend using the most optimal and shortest way of doing this.