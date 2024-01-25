```
(your mozbuild directory)/clang/clang-check -p (your obj directory)/clangd -ast-dump (yourfile) > output.txt
```

It won't work for clang-plugin-enabled obj directory, so make sure to run it with the right obj dir.