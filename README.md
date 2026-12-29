# xii-packages

Signed packages for [XII](https://github.com/odxnoj-sh/XII): 219 programs for
x86_64, 7 for i686 and 7 data files that work on both. XII already knows this
repository, so there is nothing to set up:

    cpkg update
    cpkg list
    cpkg install tetris git vim

`cpkg install` takes any number of packages and gets what they need by itself.
`man cpkg` has the rest.

## Where things are

- The packages and the signed index are in the
  [releases](https://github.com/odxnoj-sh/xii-packages/releases).
- XII 0.3.2 and later reads the asset `index3`, 0.2 to 0.3.1 read `index2`.
  The asset `index` is the old list for XII 0.1, copy it to every new release.
- `x86_64-5` has `catnip`, `pounce`, `pounce-index` and `upgrade-xii`, the
  other x86_64 packages are in `x86_64-4`. Each release has the upstream
  sources, patches and recipes of its packages in a `-sources.tar`. The current recipes are in
  [ports/packages](https://github.com/odxnoj-sh/XII/tree/main/ports/packages).
- The i686 packages were built from
  [minixel-ports](https://github.com/odxnoj-sh/minixel-ports).
- `keys/release` is the public key, the same file as `/etc/cpkg/keys/release`
  in XII. It was replaced on 25 December 2026. An older XII doesn't accept the
  new index and has to be installed again.

## Publishing

The format and the steps are in
[ports/cpkg/README.md](https://github.com/odxnoj-sh/XII/blob/main/ports/cpkg/README.md).

Never delete an old release or replace a file in it, the index links to them.
Don't make a new repository called `minixel-packages` either: this one had that
name before, and the i686 links still go through it.
