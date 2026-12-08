## Update

This is a patch release with bug fixes only; there is no new API.

* `mdbx_env_open()` on a second name for an environment already open in the
  session (a hard link, a symlink, a case variant, or a path whose lock file
  is the open environment's data file) now fails with an error. Before, it
  hung the session, or in one case reset the open environment's data file
  and lost its data.
* A database handle from a closed environment is refused by a new
  environment opened at the same path, instead of silently addressing it.
* `mdbx_dbi_sequence()` refuses a counter past 2^53 instead of returning it
  rounded.
* The bundled 'libmdbx' now compiles on Windows arm64 (a local patch,
  described in `inst/COPYRIGHTS`).

## R CMD check results

0 errors | 0 warnings | 0 notes

## Reverse dependencies

None on CRAN.

## Test environments

GitHub Actions: macOS, Windows and Ubuntu (R release), Windows (R-devel),
Ubuntu (R oldrel-1), and the `clang23`, `ubuntu-clang` and `ubuntu-gcc16`
r-devel containers. Also UBSan (clang and gcc), the `clang-asan` and `gcc-asan`
containers, LTO, gctorture, rchk, and valgrind 3.27.1 with CRAN's options.
