```bash
cd wine
git diff --no-index --no-color \
  dlls/winhttp/session.c \
  ../wine-local/dlls/winhttp/session.c > ../patches/wine-hotfixes/winhttp_session_cert_chain.patch
```
