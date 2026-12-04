# MINIXEL packages

Official signed i686 packages for MINIXEL ABI 84.
The release public modulus is stored in keys/release.

For an authorized release, run the following from the MINIXEL source tree.
Set OWNER to the publishing account and KEY to the private RSA-2048 signing
key outside all repositories. Choose a new sequence and release tag for each
update. Build the binaries with the minixel-ports recipe first.

    seq=3
    tag=assets-$seq
    out=build/packages-$seq
    export REPO_URL=https://github.com/$OWNER/minixel-packages/releases/download/$tag
    mkdir "$out"
    sh ../minixel-ports/recipes/build.sh "$out" > "$out/records"
    python3 tools/mxp.py sign stable "$seq" "$out/records" "$KEY" "$out/index"
    gh release create "$tag" "$out"/*.mxp "$out/index" --repo "$OWNER/minixel-packages" --title "$tag" --latest

Keep all previous releases. Each asset URL names its release tag and SHA-256.
The stable client entry follows the latest release:

    on|stable|https://github.com/OWNER/minixel-packages/releases/latest/download/index|release

Install the independently authenticated 256-byte public modulus in
/etc/mxp/keys/release before enabling the repository. For rotation, provision
the replacement key locally before switching to a higher sequence signed by
that key. For static HTTPS hosting, set REPO_URL to the immutable asset
directory, upload assets first, then rename the signed index into place at
the configured index URL.
