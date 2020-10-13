Try something like

```
./mach static-analysis check --checks "-*, mozilla-can-run-script" editor/libeditor/ > output.txt
```

Note that sccache is not compatible with `static-analysis check`, but it's not useful anyway in COVID-19 era.

If a method already returns a `RefPtr` but the check still requires a strong reference, use [`MOZ_KnownLive` for a workaround](https://bugzilla.mozilla.org/show_bug.cgi?id=1506441).