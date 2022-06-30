https://bugzilla.mozilla.org/show_bug.cgi?id=1766038#c5

>Thanks, triggering `toolchain-win64-clang-tidy` helped (which is only available with "Use full job list") and `./mach static-analysis install C:\Users\sasch\Downloads\clang-tidy.tar.zst` (which somehow failed to unzip at the first try but worked at repeated tries. It just unzips things to `./mozbuild/clang-tools/`, though.)