### Using CLI options

You can provide one more ID's of checks to disable using option `-I`/`--ignore`:

```bash
perfecto -I PF2,PF12 myapp.spec
```

### Using `ignore` directive
Use directive `ignore` in your spec file to disable any alerts for the next line:

```spec
pushd libressl-%{libre_ver}
  mkdir build
  # perfecto:ignore
  ./configure --prefix=$(pwd)/build --enable-shared=no
  %{__make} %{?_smp_mflags}
  %{__make} install
popd
```

You can provide number of lines to ignore:

```bash
# perfecto:ignore 4
Source1:  %{name}-%{version}-1.tar.gz
Source2:  %{name}-%{version}-2.tar.gz
Source3:  %{name}-%{version}-3.tar.gz
Source4:  %{name}-%{version}-4.tar.gz
```
