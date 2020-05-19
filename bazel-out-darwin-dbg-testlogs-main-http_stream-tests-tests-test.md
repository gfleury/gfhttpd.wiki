```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/http_stream/tests:tests
-----------------------------------------------------------------------------
==77477== Memcheck, a memory error detector
==77477== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==77477== Using Valgrind-3.16.0.GIT and LibVEX; rerun with -h for copyright info
==77477== Command: main/http_stream/tests/tests
==77477== 
--77477-- run: /usr/bin/dsymutil "main/http_stream/tests/tests"
==77477== 
==77477== HEAP SUMMARY:
==77477==     in use at exit: 237,255 bytes in 531 blocks
==77477==   total heap usage: 589 allocs, 58 frees, 411,479 bytes allocated
==77477== 
==77477== LEAK SUMMARY:
==77477==    definitely lost: 0 bytes in 0 blocks
==77477==    indirectly lost: 0 bytes in 0 blocks
==77477==      possibly lost: 0 bytes in 0 blocks
==77477==    still reachable: 0 bytes in 0 blocks
==77477==         suppressed: 237,255 bytes in 531 blocks
==77477== 
==77477== For lists of detected and suppressed errors, rerun with: -s
==77477== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 113 from 99)
```
