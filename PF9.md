### Description

Checks header for required tags.

### Problematic code
```specfile
Summary:  Test spec for perfecto
Name:     perfecto-spec
Version:  1.0.0
Release:  0%{?dist}
License:  MIT
```

### Correct code
```specfile
Summary:  Test spec for perfecto
Name:     perfecto-spec
Version:  1.0.0
Release:  0%{?dist}
Group:    System Environment/Base
License:  MIT
URL:      https://domain.com
```

### Rationale

`URL` contains information about the official site of the project and could be used by users for searching for additional information. `Group` contains information used by various applications for creating repository listing pages (_like [`repoview`](https://github.com/essentialkaos/repoview-kaos#readme) for example_).

![warning](https://gh.kaos.st/l/warning.svg) ![error](https://raw.githubusercontent.com/essentialkaos/perfecto/develop/.github/images/badges/error.svg)