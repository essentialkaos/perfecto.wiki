<p align="right"><img src="https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/warning.svg" /></p>

### Description

Checks changelog for misformatted records.

### Problematic code
```specfile
%changelog
* Thu Jan 25 2018 John Doe <john@doe.com> - 1.0.1
- Something changed
```

```specfile
%changelog
* Wed Jan 24 2018 John Doe <john@doe.com> 1.0.0-0
- Something changed
```

### Correct code
```specfile
%changelog
* Wed Jan 24 2018 John Doe <john@doe.com> - 1.0.0-0
```

### Rationale

There are some valid formats for changelog records. But we recommend using the most popular and utter form.

### Links

- https://docs.fedoraproject.org/en-US/packaging-guidelines/#changelogs