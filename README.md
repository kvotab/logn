# Lognormal Conversions

Convert between the parameterisations of the lognormal distribution: μ and σ,
the geometric mean and the geometric standard deviation, the arithmetic mean
and standard deviation, the mode, the CV, an error factor, percentiles or an
interval. Any two numbers give the rest, one distribution at a time or a whole
table of them.

**On the web:** <https://kvotab.se/logn.html>

This repository holds Lognormal Conversions on its own: the page `logn.html`
and its folder `logn/`, with the files of the site that they use, at the same
paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/logn.html>. [logn/README.md](logn/README.md)
says more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
