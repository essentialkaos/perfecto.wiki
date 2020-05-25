### Description

Checks `build`, `install`, and `clean` scriptlets for using variables instead of macroses.

### Problematic code
```specfile
%build
gcc $RPM_OPT_FLAGS -o myapp myapp.c

%install
rm -rf %{buildroot}

install -pm myapp $RPM_BUILD_ROOT%{_usr}/
```

### Correct code
```specfile
%build
gcc %{optflags} -o myapp myapp.c

%install
rm -rf %{buildroot}

install -pm myapp %{buildroot}%{_usr}/
```

### Rationale

`$RPM_BUILD_ROOT` and `$RPM_OPT_FLAGS` variables contain the same data as `%{buildroot}` and `%{optflags}` macroses.

![error](https://gh.kaos.st/l/error.svg)