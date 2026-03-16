# Useful notes to self

## Generate .patch file

In `patch_src/winhttp_session_cert_chain`:

```bash
cd wine
git diff --no-index --no-color \
  dlls/winhttp/session.c \
  ../wine-local/dlls/winhttp/session.c > ../patches/wine-hotfixes/winhttp_session_cert_chain.patch
cd ..
```

## Pull in changes

In `patch/winhttp_session_cert_chain`:

```bash
git checkout "patch_src/winhttp_session_cert_chain" -- patches/wine-hotfixes/winhttp_session_cert_chain.patch
```

```bash
git checkout "patch_src/winhttp_session_cert_chain" -- patches/protonprep-valve-staging.sh
```
