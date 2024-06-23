<p align="right"><img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/warning.svg" /></p>

### Description

Checks all scriptlets for using paths instead of macroses.

### Problematic code
```specfile
%install
rm -rf %{buildroot}

install -pm 644 file %{buildroot}/etc/myapp.conf
```

### Correct code
```specfile
%install
rm -rf %{buildroot}

install -pm 644 file %{buildroot}%{_sysconfdir}/myapp.conf
```

### Rationale
The macros for build system invocations (for example, `%configure`, `%cmake`, or `%meson`) use the values defined by RPM to set installation paths for packages. So, it's usually preferable to not hard-code these paths in spec files either, but use the same macros for consistency.

### Links

- https://docs.fedoraproject.org/en-US/packaging-guidelines/RPMMacros/