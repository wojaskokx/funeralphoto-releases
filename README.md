# FuneralPhoto Releases

Publiczny kanal aktualizacji aplikacji FuneralPhoto.

## Windows

Aplikacja Windows pyta Supabase Edge Function `app-version` z parametrem `platform=windows`. Edge Function wybiera najnowszy GitHub Release z tego repo i szuka assetu pasujacego do wzorca:

```text
FuneralPhoto-Windows-*
```

Publikuj paczki Windows jako np.:

```text
FuneralPhoto-Windows-1.0.0-x64.zip
FuneralPhoto-Windows-1.0.0-x64.msi
FuneralPhoto-Windows-1.0.0-x64.msix
```

Nie wrzucaj tutaj paczek macOS pod nazwami pasujacymi do Windows. MacOS i Windows sa rozdzielane po parametrze `platform` oraz zmiennych Supabase `MACOS_*` / `WINDOWS_*`.
