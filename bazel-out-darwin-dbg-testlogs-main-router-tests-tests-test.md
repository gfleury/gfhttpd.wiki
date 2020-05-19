```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==77496== Memcheck, a memory error detector
==77496== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==77496== Using Valgrind-3.16.0.GIT and LibVEX; rerun with -h for copyright info
==77496== Command: main/router/tests/tests
==77496== 
--77496-- run: /usr/bin/dsymutil "main/router/tests/tests"
==77496== 
==77496== HEAP SUMMARY:
==77496==     in use at exit: 237,221 bytes in 531 blocks
==77496==   total heap usage: 588 allocs, 57 frees, 395,037 bytes allocated
==77496== 
==77496== LEAK SUMMARY:
==77496==    definitely lost: 0 bytes in 0 blocks
==77496==    indirectly lost: 0 bytes in 0 blocks
==77496==      possibly lost: 0 bytes in 0 blocks
==77496==    still reachable: 0 bytes in 0 blocks
==77496==         suppressed: 237,221 bytes in 531 blocks
==77496== 
==77496== For lists of detected and suppressed errors, rerun with: -s
==77496== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 107 from 99)
```
