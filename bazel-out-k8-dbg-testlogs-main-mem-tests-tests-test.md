```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==7694== Memcheck, a memory error detector
==7694== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==7694== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==7694== Command: main/mem/tests/tests
==7694== 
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
==7694== 
==7694== HEAP SUMMARY:
==7694==     in use at exit: 72,704 bytes in 1 blocks
==7694==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==7694== 
==7694== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==7694==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7694==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==7694==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==7694==    by 0x40107DA: call_init (dl-init.c:30)
==7694==    by 0x40107DA: _dl_init (dl-init.c:120)
==7694==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==7694== 
==7694== LEAK SUMMARY:
==7694==    definitely lost: 0 bytes in 0 blocks
==7694==    indirectly lost: 0 bytes in 0 blocks
==7694==      possibly lost: 0 bytes in 0 blocks
==7694==    still reachable: 72,704 bytes in 1 blocks
==7694==         suppressed: 0 bytes in 0 blocks
==7694== 
==7694== For counts of detected and suppressed errors, rerun with: -v
==7694== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
