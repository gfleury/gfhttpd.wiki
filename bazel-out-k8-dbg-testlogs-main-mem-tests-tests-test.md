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
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==9985== Memcheck, a memory error detector
==9985== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==9985== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==9985== Command: main/mem/tests/tests
==9985== 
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
==9985== 
==9985== HEAP SUMMARY:
==9985==     in use at exit: 72,704 bytes in 1 blocks
==9985==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==9985== 
==9985== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==9985==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9985==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==9985==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==9985==    by 0x40107DA: call_init (dl-init.c:30)
==9985==    by 0x40107DA: _dl_init (dl-init.c:120)
==9985==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==9985== 
==9985== LEAK SUMMARY:
==9985==    definitely lost: 0 bytes in 0 blocks
==9985==    indirectly lost: 0 bytes in 0 blocks
==9985==      possibly lost: 0 bytes in 0 blocks
==9985==    still reachable: 72,704 bytes in 1 blocks
==9985==         suppressed: 0 bytes in 0 blocks
==9985== 
==9985== For counts of detected and suppressed errors, rerun with: -v
==9985== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==8587== Memcheck, a memory error detector
==8587== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==8587== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==8587== Command: main/mem/tests/tests
==8587== 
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
==8587== 
==8587== HEAP SUMMARY:
==8587==     in use at exit: 72,704 bytes in 1 blocks
==8587==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==8587== 
==8587== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==8587==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==8587==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==8587==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==8587==    by 0x40107DA: call_init (dl-init.c:30)
==8587==    by 0x40107DA: _dl_init (dl-init.c:120)
==8587==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==8587== 
==8587== LEAK SUMMARY:
==8587==    definitely lost: 0 bytes in 0 blocks
==8587==    indirectly lost: 0 bytes in 0 blocks
==8587==      possibly lost: 0 bytes in 0 blocks
==8587==    still reachable: 72,704 bytes in 1 blocks
==8587==         suppressed: 0 bytes in 0 blocks
==8587== 
==8587== For counts of detected and suppressed errors, rerun with: -v
==8587== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==15120== Memcheck, a memory error detector
==15120== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15120== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15120== Command: main/mem/tests/tests
==15120== 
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
==15120== 
==15120== HEAP SUMMARY:
==15120==     in use at exit: 72,704 bytes in 1 blocks
==15120==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==15120== 
==15120== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15120==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15120==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15120==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15120==    by 0x40107DA: call_init (dl-init.c:30)
==15120==    by 0x40107DA: _dl_init (dl-init.c:120)
==15120==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15120== 
==15120== LEAK SUMMARY:
==15120==    definitely lost: 0 bytes in 0 blocks
==15120==    indirectly lost: 0 bytes in 0 blocks
==15120==      possibly lost: 0 bytes in 0 blocks
==15120==    still reachable: 72,704 bytes in 1 blocks
==15120==         suppressed: 0 bytes in 0 blocks
==15120== 
==15120== For counts of detected and suppressed errors, rerun with: -v
==15120== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==15050== Memcheck, a memory error detector
==15050== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15050== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15050== Command: main/mem/tests/tests
==15050== 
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
==15050== 
==15050== HEAP SUMMARY:
==15050==     in use at exit: 72,704 bytes in 1 blocks
==15050==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==15050== 
==15050== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15050==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15050==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15050==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15050==    by 0x40107DA: call_init (dl-init.c:30)
==15050==    by 0x40107DA: _dl_init (dl-init.c:120)
==15050==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15050== 
==15050== LEAK SUMMARY:
==15050==    definitely lost: 0 bytes in 0 blocks
==15050==    indirectly lost: 0 bytes in 0 blocks
==15050==      possibly lost: 0 bytes in 0 blocks
==15050==    still reachable: 72,704 bytes in 1 blocks
==15050==         suppressed: 0 bytes in 0 blocks
==15050== 
==15050== For counts of detected and suppressed errors, rerun with: -v
==15050== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==8775== Memcheck, a memory error detector
==8775== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==8775== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==8775== Command: main/mem/tests/tests
==8775== 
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
==8775== 
==8775== HEAP SUMMARY:
==8775==     in use at exit: 72,704 bytes in 1 blocks
==8775==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==8775== 
==8775== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==8775==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==8775==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==8775==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==8775==    by 0x40107DA: call_init (dl-init.c:30)
==8775==    by 0x40107DA: _dl_init (dl-init.c:120)
==8775==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==8775== 
==8775== LEAK SUMMARY:
==8775==    definitely lost: 0 bytes in 0 blocks
==8775==    indirectly lost: 0 bytes in 0 blocks
==8775==      possibly lost: 0 bytes in 0 blocks
==8775==    still reachable: 72,704 bytes in 1 blocks
==8775==         suppressed: 0 bytes in 0 blocks
==8775== 
==8775== For counts of detected and suppressed errors, rerun with: -v
==8775== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==8428== Memcheck, a memory error detector
==8428== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==8428== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==8428== Command: main/mem/tests/tests
==8428== 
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
==8428== 
==8428== HEAP SUMMARY:
==8428==     in use at exit: 72,704 bytes in 1 blocks
==8428==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==8428== 
==8428== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==8428==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==8428==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==8428==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==8428==    by 0x40107DA: call_init (dl-init.c:30)
==8428==    by 0x40107DA: _dl_init (dl-init.c:120)
==8428==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==8428== 
==8428== LEAK SUMMARY:
==8428==    definitely lost: 0 bytes in 0 blocks
==8428==    indirectly lost: 0 bytes in 0 blocks
==8428==      possibly lost: 0 bytes in 0 blocks
==8428==    still reachable: 72,704 bytes in 1 blocks
==8428==         suppressed: 0 bytes in 0 blocks
==8428== 
==8428== For counts of detected and suppressed errors, rerun with: -v
==8428== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==11627== Memcheck, a memory error detector
==11627== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==11627== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==11627== Command: main/mem/tests/tests
==11627== 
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
==11627== 
==11627== HEAP SUMMARY:
==11627==     in use at exit: 72,704 bytes in 1 blocks
==11627==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==11627== 
==11627== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==11627==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==11627==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==11627==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==11627==    by 0x40107DA: call_init (dl-init.c:30)
==11627==    by 0x40107DA: _dl_init (dl-init.c:120)
==11627==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==11627== 
==11627== LEAK SUMMARY:
==11627==    definitely lost: 0 bytes in 0 blocks
==11627==    indirectly lost: 0 bytes in 0 blocks
==11627==      possibly lost: 0 bytes in 0 blocks
==11627==    still reachable: 72,704 bytes in 1 blocks
==11627==         suppressed: 0 bytes in 0 blocks
==11627== 
==11627== For counts of detected and suppressed errors, rerun with: -v
==11627== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==15036== Memcheck, a memory error detector
==15036== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15036== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15036== Command: main/mem/tests/tests
==15036== 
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
==15036== 
==15036== HEAP SUMMARY:
==15036==     in use at exit: 72,704 bytes in 1 blocks
==15036==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==15036== 
==15036== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15036==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15036==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15036==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15036==    by 0x40107DA: call_init (dl-init.c:30)
==15036==    by 0x40107DA: _dl_init (dl-init.c:120)
==15036==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15036== 
==15036== LEAK SUMMARY:
==15036==    definitely lost: 0 bytes in 0 blocks
==15036==    indirectly lost: 0 bytes in 0 blocks
==15036==      possibly lost: 0 bytes in 0 blocks
==15036==    still reachable: 72,704 bytes in 1 blocks
==15036==         suppressed: 0 bytes in 0 blocks
==15036== 
==15036== For counts of detected and suppressed errors, rerun with: -v
==15036== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==15064== Memcheck, a memory error detector
==15064== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15064== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15064== Command: main/mem/tests/tests
==15064== 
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
==15064== 
==15064== HEAP SUMMARY:
==15064==     in use at exit: 72,704 bytes in 1 blocks
==15064==   total heap usage: 519 allocs, 518 frees, 405,641 bytes allocated
==15064== 
==15064== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15064==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15064==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15064==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15064==    by 0x40107DA: call_init (dl-init.c:30)
==15064==    by 0x40107DA: _dl_init (dl-init.c:120)
==15064==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15064== 
==15064== LEAK SUMMARY:
==15064==    definitely lost: 0 bytes in 0 blocks
==15064==    indirectly lost: 0 bytes in 0 blocks
==15064==      possibly lost: 0 bytes in 0 blocks
==15064==    still reachable: 72,704 bytes in 1 blocks
==15064==         suppressed: 0 bytes in 0 blocks
==15064== 
==15064== For counts of detected and suppressed errors, rerun with: -v
==15064== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==7663== Memcheck, a memory error detector
==7663== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==7663== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==7663== Command: main/mem/tests/tests
==7663== 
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
mem_pool: 0
	free avail: 262064
mem_pool: 0
	free avail: 251904
mem_pool: 0
	free avail: 241664
mem_pool: 0
	free avail: 221184
mem_pool: 0
	free avail: 257024
mem_pool: 0
	free avail: 259584
mem_pool: 0
	free avail: 260864
mem_pool: 0
	free avail: 261504
mem_pool: 0
	free avail: 180224
mem_pool: 0
	free avail: 98304
==7663== 
==7663== HEAP SUMMARY:
==7663==     in use at exit: 72,704 bytes in 1 blocks
==7663==   total heap usage: 528 allocs, 527 frees, 2,797,793 bytes allocated
==7663== 
==7663== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==7663==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7663==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==7663==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==7663==    by 0x40107DA: call_init (dl-init.c:30)
==7663==    by 0x40107DA: _dl_init (dl-init.c:120)
==7663==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==7663== 
==7663== LEAK SUMMARY:
==7663==    definitely lost: 0 bytes in 0 blocks
==7663==    indirectly lost: 0 bytes in 0 blocks
==7663==      possibly lost: 0 bytes in 0 blocks
==7663==    still reachable: 72,704 bytes in 1 blocks
==7663==         suppressed: 0 bytes in 0 blocks
==7663== 
==7663== For counts of detected and suppressed errors, rerun with: -v
==7663== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==14998== Memcheck, a memory error detector
==14998== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14998== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14998== Command: main/mem/tests/tests
==14998== 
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
mem_pool: 0
	free avail: 262064
mem_pool: 0
	free avail: 251904
mem_pool: 0
	free avail: 241664
mem_pool: 0
	free avail: 221184
mem_pool: 0
	free avail: 257024
mem_pool: 0
	free avail: 259584
mem_pool: 0
	free avail: 260864
mem_pool: 0
	free avail: 261504
mem_pool: 0
	free avail: 180224
mem_pool: 0
	free avail: 98304
==14998== 
==14998== HEAP SUMMARY:
==14998==     in use at exit: 72,704 bytes in 1 blocks
==14998==   total heap usage: 528 allocs, 527 frees, 2,797,793 bytes allocated
==14998== 
==14998== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==14998==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14998==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14998==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14998==    by 0x40107DA: call_init (dl-init.c:30)
==14998==    by 0x40107DA: _dl_init (dl-init.c:120)
==14998==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14998== 
==14998== LEAK SUMMARY:
==14998==    definitely lost: 0 bytes in 0 blocks
==14998==    indirectly lost: 0 bytes in 0 blocks
==14998==      possibly lost: 0 bytes in 0 blocks
==14998==    still reachable: 72,704 bytes in 1 blocks
==14998==         suppressed: 0 bytes in 0 blocks
==14998== 
==14998== For counts of detected and suppressed errors, rerun with: -v
==14998== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==7675== Memcheck, a memory error detector
==7675== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==7675== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==7675== Command: main/mem/tests/tests
==7675== 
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
mem_pool: 0
	free avail: 262064
mem_pool: 0
	free avail: 251904
mem_pool: 0
	free avail: 241664
mem_pool: 0
	free avail: 221184
mem_pool: 0
	free avail: 257024
mem_pool: 0
	free avail: 259584
mem_pool: 0
	free avail: 260864
mem_pool: 0
	free avail: 261504
mem_pool: 0
	free avail: 180224
mem_pool: 0
	free avail: 98304
==7675== 
==7675== HEAP SUMMARY:
==7675==     in use at exit: 72,704 bytes in 1 blocks
==7675==   total heap usage: 528 allocs, 527 frees, 2,797,793 bytes allocated
==7675== 
==7675== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==7675==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7675==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==7675==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==7675==    by 0x40107DA: call_init (dl-init.c:30)
==7675==    by 0x40107DA: _dl_init (dl-init.c:120)
==7675==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==7675== 
==7675== LEAK SUMMARY:
==7675==    definitely lost: 0 bytes in 0 blocks
==7675==    indirectly lost: 0 bytes in 0 blocks
==7675==      possibly lost: 0 bytes in 0 blocks
==7675==    still reachable: 72,704 bytes in 1 blocks
==7675==         suppressed: 0 bytes in 0 blocks
==7675== 
==7675== For counts of detected and suppressed errors, rerun with: -v
==7675== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==7682== Memcheck, a memory error detector
==7682== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==7682== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==7682== Command: main/mem/tests/tests
==7682== 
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
mem_pool: 0
	free avail: 262064
mem_pool: 0
	free avail: 251904
mem_pool: 0
	free avail: 241664
mem_pool: 0
	free avail: 221184
mem_pool: 0
	free avail: 257024
mem_pool: 0
	free avail: 259584
mem_pool: 0
	free avail: 260864
mem_pool: 0
	free avail: 261504
mem_pool: 0
	free avail: 180224
mem_pool: 0
	free avail: 98304
==7682== 
==7682== HEAP SUMMARY:
==7682==     in use at exit: 72,704 bytes in 1 blocks
==7682==   total heap usage: 528 allocs, 527 frees, 2,797,793 bytes allocated
==7682== 
==7682== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==7682==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7682==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==7682==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==7682==    by 0x40107DA: call_init (dl-init.c:30)
==7682==    by 0x40107DA: _dl_init (dl-init.c:120)
==7682==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==7682== 
==7682== LEAK SUMMARY:
==7682==    definitely lost: 0 bytes in 0 blocks
==7682==    indirectly lost: 0 bytes in 0 blocks
==7682==      possibly lost: 0 bytes in 0 blocks
==7682==    still reachable: 72,704 bytes in 1 blocks
==7682==         suppressed: 0 bytes in 0 blocks
==7682== 
==7682== For counts of detected and suppressed errors, rerun with: -v
==7682== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/mem/tests:tests
-----------------------------------------------------------------------------
==7657== Memcheck, a memory error detector
==7657== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==7657== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==7657== Command: main/mem/tests/tests
==7657== 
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
mem_pool: 0
	free avail: 262064
mem_pool: 0
	free avail: 251904
mem_pool: 0
	free avail: 241664
mem_pool: 0
	free avail: 221184
mem_pool: 0
	free avail: 257024
mem_pool: 0
	free avail: 259584
mem_pool: 0
	free avail: 260864
mem_pool: 0
	free avail: 261504
mem_pool: 0
	free avail: 180224
mem_pool: 0
	free avail: 98304
==7657== 
==7657== HEAP SUMMARY:
==7657==     in use at exit: 72,704 bytes in 1 blocks
==7657==   total heap usage: 528 allocs, 527 frees, 2,797,793 bytes allocated
==7657== 
==7657== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==7657==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7657==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==7657==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==7657==    by 0x40107DA: call_init (dl-init.c:30)
==7657==    by 0x40107DA: _dl_init (dl-init.c:120)
==7657==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==7657== 
==7657== LEAK SUMMARY:
==7657==    definitely lost: 0 bytes in 0 blocks
==7657==    indirectly lost: 0 bytes in 0 blocks
==7657==      possibly lost: 0 bytes in 0 blocks
==7657==    still reachable: 72,704 bytes in 1 blocks
==7657==         suppressed: 0 bytes in 0 blocks
==7657== 
==7657== For counts of detected and suppressed errors, rerun with: -v
==7657== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
