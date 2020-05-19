```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==91948== Memcheck, a memory error detector
==91948== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==91948== Using Valgrind-3.16.0.GIT and LibVEX; rerun with -h for copyright info
==91948== Command: main/mem/tests/tests
==91948== 
--91948-- run: /usr/bin/dsymutil "main/mem/tests/tests"
mem_pool: 0
	free avail: 624
mem_pool: 0
	free avail: 0
mem_pool: 1
	free avail: 624
mem_pool: 0
	free avail: 0
mem_pool: 1
	free avail: 0
mem_pool: 2
	free avail: 624
==91948== 
==91948== HEAP SUMMARY:
==91948==     in use at exit: 241,358 bytes in 533 blocks
==91948==   total heap usage: 1,107 allocs, 574 frees, 728,015 bytes allocated
==91948== 
==91948== LEAK SUMMARY:
==91948==    definitely lost: 0 bytes in 0 blocks
==91948==    indirectly lost: 0 bytes in 0 blocks
==91948==      possibly lost: 0 bytes in 0 blocks
==91948==    still reachable: 0 bytes in 0 blocks
==91948==         suppressed: 241,358 bytes in 533 blocks
==91948== 
==91948== For lists of detected and suppressed errors, rerun with: -s
==91948== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 114 from 100)
```
