<p align="right"><img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/warning.svg" /></p>

### Description

Checks `build`, `install` and `check` scriptlets for using `make` which can be simplified.

### Problematic code
```specfile
%build
make -j2

%install
rm -rf %{buildroot}

make DESTDIR=%{buildroot} install
```

### Correct code
```specfile
%build
%{__make} %{?_smp_mflags}

%install
rm -rf %{buildroot}

%{make_install}
```

### Links

- https://docs.fedoraproject.org/en-US/packaging-guidelines/#_parallel_make
- https://docs.fedoraproject.org/en-US/packaging-guidelines/#_why_the_makeinstall_macro_should_not_be_used