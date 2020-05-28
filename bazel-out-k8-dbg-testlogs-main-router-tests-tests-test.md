```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14427== Memcheck, a memory error detector
==14427== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14427== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14427== Command: main/router/tests/tests
==14427== 
==14427== 
==14427== HEAP SUMMARY:
==14427==     in use at exit: 73,008 bytes in 2 blocks
==14427==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==14427== 
==14427== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==14427==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14427==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14427==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14427==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14427==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14427==    by 0x65FE4D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14427==    by 0x65FDBF: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14427==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14427==    by 0x660A8C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14427==    by 0x59067BE: (below main) (libc-start.c:247)
==14427== 
==14427== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==14427==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14427==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14427==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14427==    by 0x40107DA: call_init (dl-init.c:30)
==14427==    by 0x40107DA: _dl_init (dl-init.c:120)
==14427==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14427== 
==14427== LEAK SUMMARY:
==14427==    definitely lost: 0 bytes in 0 blocks
==14427==    indirectly lost: 0 bytes in 0 blocks
==14427==      possibly lost: 304 bytes in 1 blocks
==14427==    still reachable: 72,704 bytes in 1 blocks
==14427==         suppressed: 0 bytes in 0 blocks
==14427== 
==14427== For counts of detected and suppressed errors, rerun with: -v
==14427== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==15064== Memcheck, a memory error detector
==15064== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15064== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15064== Command: main/router/tests/tests
==15064== 
==15064== 
==15064== HEAP SUMMARY:
==15064==     in use at exit: 73,008 bytes in 2 blocks
==15064==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==15064== 
==15064== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==15064==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15064==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==15064==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==15064==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==15064==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==15064==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==15064==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==15064==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==15064==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==15064==    by 0x59067BE: (below main) (libc-start.c:247)
==15064== 
==15064== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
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
==15064==      possibly lost: 304 bytes in 1 blocks
==15064==    still reachable: 72,704 bytes in 1 blocks
==15064==         suppressed: 0 bytes in 0 blocks
==15064== 
==15064== For counts of detected and suppressed errors, rerun with: -v
==15064== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14976== Memcheck, a memory error detector
==14976== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14976== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14976== Command: main/router/tests/tests
==14976== 
==14976== 
==14976== HEAP SUMMARY:
==14976==     in use at exit: 73,008 bytes in 2 blocks
==14976==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==14976== 
==14976== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==14976==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14976==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14976==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14976==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14976==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14976==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==14976==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14976==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14976==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14976==    by 0x59067BE: (below main) (libc-start.c:247)
==14976== 
==14976== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==14976==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14976==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14976==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14976==    by 0x40107DA: call_init (dl-init.c:30)
==14976==    by 0x40107DA: _dl_init (dl-init.c:120)
==14976==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14976== 
==14976== LEAK SUMMARY:
==14976==    definitely lost: 0 bytes in 0 blocks
==14976==    indirectly lost: 0 bytes in 0 blocks
==14976==      possibly lost: 304 bytes in 1 blocks
==14976==    still reachable: 72,704 bytes in 1 blocks
==14976==         suppressed: 0 bytes in 0 blocks
==14976== 
==14976== For counts of detected and suppressed errors, rerun with: -v
==14976== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14975== Memcheck, a memory error detector
==14975== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14975== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14975== Command: main/router/tests/tests
==14975== 
==14975== 
==14975== HEAP SUMMARY:
==14975==     in use at exit: 73,008 bytes in 2 blocks
==14975==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==14975== 
==14975== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==14975==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14975==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14975==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14975==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14975==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14975==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==14975==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14975==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14975==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14975==    by 0x59067BE: (below main) (libc-start.c:247)
==14975== 
==14975== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==14975==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14975==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14975==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14975==    by 0x40107DA: call_init (dl-init.c:30)
==14975==    by 0x40107DA: _dl_init (dl-init.c:120)
==14975==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14975== 
==14975== LEAK SUMMARY:
==14975==    definitely lost: 0 bytes in 0 blocks
==14975==    indirectly lost: 0 bytes in 0 blocks
==14975==      possibly lost: 304 bytes in 1 blocks
==14975==    still reachable: 72,704 bytes in 1 blocks
==14975==         suppressed: 0 bytes in 0 blocks
==14975== 
==14975== For counts of detected and suppressed errors, rerun with: -v
==14975== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14950== Memcheck, a memory error detector
==14950== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14950== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14950== Command: main/router/tests/tests
==14950== 
==14950== 
==14950== HEAP SUMMARY:
==14950==     in use at exit: 73,008 bytes in 2 blocks
==14950==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==14950== 
==14950== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==14950==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14950==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14950==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14950==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14950==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14950==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==14950==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14950==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14950==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14950==    by 0x59067BE: (below main) (libc-start.c:247)
==14950== 
==14950== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==14950==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14950==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14950==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14950==    by 0x40107DA: call_init (dl-init.c:30)
==14950==    by 0x40107DA: _dl_init (dl-init.c:120)
==14950==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14950== 
==14950== LEAK SUMMARY:
==14950==    definitely lost: 0 bytes in 0 blocks
==14950==    indirectly lost: 0 bytes in 0 blocks
==14950==      possibly lost: 304 bytes in 1 blocks
==14950==    still reachable: 72,704 bytes in 1 blocks
==14950==         suppressed: 0 bytes in 0 blocks
==14950== 
==14950== For counts of detected and suppressed errors, rerun with: -v
==14950== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14900== Memcheck, a memory error detector
==14900== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14900== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14900== Command: main/router/tests/tests
==14900== 
==14900== 
==14900== HEAP SUMMARY:
==14900==     in use at exit: 73,008 bytes in 2 blocks
==14900==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==14900== 
==14900== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==14900==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14900==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14900==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14900==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14900==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14900==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==14900==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14900==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14900==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14900==    by 0x59067BE: (below main) (libc-start.c:247)
==14900== 
==14900== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==14900==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14900==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14900==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14900==    by 0x40107DA: call_init (dl-init.c:30)
==14900==    by 0x40107DA: _dl_init (dl-init.c:120)
==14900==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14900== 
==14900== LEAK SUMMARY:
==14900==    definitely lost: 0 bytes in 0 blocks
==14900==    indirectly lost: 0 bytes in 0 blocks
==14900==      possibly lost: 304 bytes in 1 blocks
==14900==    still reachable: 72,704 bytes in 1 blocks
==14900==         suppressed: 0 bytes in 0 blocks
==14900== 
==14900== For counts of detected and suppressed errors, rerun with: -v
==14900== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14955== Memcheck, a memory error detector
==14955== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14955== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14955== Command: main/router/tests/tests
==14955== 
==14955== 
==14955== HEAP SUMMARY:
==14955==     in use at exit: 73,008 bytes in 2 blocks
==14955==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==14955== 
==14955== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==14955==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14955==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14955==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14955==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14955==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14955==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==14955==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14955==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14955==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14955==    by 0x59067BE: (below main) (libc-start.c:247)
==14955== 
==14955== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==14955==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14955==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14955==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14955==    by 0x40107DA: call_init (dl-init.c:30)
==14955==    by 0x40107DA: _dl_init (dl-init.c:120)
==14955==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14955== 
==14955== LEAK SUMMARY:
==14955==    definitely lost: 0 bytes in 0 blocks
==14955==    indirectly lost: 0 bytes in 0 blocks
==14955==      possibly lost: 304 bytes in 1 blocks
==14955==    still reachable: 72,704 bytes in 1 blocks
==14955==         suppressed: 0 bytes in 0 blocks
==14955== 
==14955== For counts of detected and suppressed errors, rerun with: -v
==14955== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14980== Memcheck, a memory error detector
==14980== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14980== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14980== Command: main/router/tests/tests
==14980== 
==14980== 
==14980== HEAP SUMMARY:
==14980==     in use at exit: 73,008 bytes in 2 blocks
==14980==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==14980== 
==14980== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==14980==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14980==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14980==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14980==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14980==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14980==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==14980==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14980==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14980==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14980==    by 0x59067BE: (below main) (libc-start.c:247)
==14980== 
==14980== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==14980==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14980==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14980==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14980==    by 0x40107DA: call_init (dl-init.c:30)
==14980==    by 0x40107DA: _dl_init (dl-init.c:120)
==14980==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14980== 
==14980== LEAK SUMMARY:
==14980==    definitely lost: 0 bytes in 0 blocks
==14980==    indirectly lost: 0 bytes in 0 blocks
==14980==      possibly lost: 304 bytes in 1 blocks
==14980==    still reachable: 72,704 bytes in 1 blocks
==14980==         suppressed: 0 bytes in 0 blocks
==14980== 
==14980== For counts of detected and suppressed errors, rerun with: -v
==14980== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==15037== Memcheck, a memory error detector
==15037== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15037== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15037== Command: main/router/tests/tests
==15037== 
==15037== 
==15037== HEAP SUMMARY:
==15037==     in use at exit: 73,008 bytes in 2 blocks
==15037==   total heap usage: 2 allocs, 0 frees, 73,008 bytes allocated
==15037== 
==15037== 304 bytes in 1 blocks are possibly lost in loss record 1 of 2
==15037==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15037==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==15037==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==15037==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==15037==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==15037==    by 0x65FDFD: _cgo_try_pthread_create (gcc_libinit.c:100)
==15037==    by 0x65FD6F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==15037==    by 0x47CDF6: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==15037==    by 0x660A3C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==15037==    by 0x59067BE: (below main) (libc-start.c:247)
==15037== 
==15037== 72,704 bytes in 1 blocks are still reachable in loss record 2 of 2
==15037==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15037==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15037==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15037==    by 0x40107DA: call_init (dl-init.c:30)
==15037==    by 0x40107DA: _dl_init (dl-init.c:120)
==15037==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15037== 
==15037== LEAK SUMMARY:
==15037==    definitely lost: 0 bytes in 0 blocks
==15037==    indirectly lost: 0 bytes in 0 blocks
==15037==      possibly lost: 304 bytes in 1 blocks
==15037==    still reachable: 72,704 bytes in 1 blocks
==15037==         suppressed: 0 bytes in 0 blocks
==15037== 
==15037== For counts of detected and suppressed errors, rerun with: -v
==15037== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14930== Memcheck, a memory error detector
==14930== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14930== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14930== Command: main/router/tests/tests
==14930== 
Module go_example choosen for /example_mod==14930== Warning: set address range perms: large range [0xb2c7000, 0x2b2c7000) (noaccess)
==14930== Warning: client switching stacks?  SP change: 0x6ac5df0 --> 0xc0000387d8
==14930==          to suppress, use: --max-stackframe=824521992680 or greater
==14930== Warning: client switching stacks?  SP change: 0xc000038780 --> 0x6ac5ec0
==14930==          to suppress, use: --max-stackframe=824521992384 or greater

==14930== Warning: client switching stacks?  SP change: 0x6ac5ec0 --> 0xc000038780
==14930==          to suppress, use: --max-stackframe=824521992384 or greater
==14930==          further instances of this message will not be shown.
==14930== Thread 2:
==14930== Conditional jump or move depends on uninitialised value(s)
==14930==    at 0x4A9C69: runtime.adjustframe (GOROOT/src/runtime/stack.go:545)
==14930==    by 0x4B4CB1: runtime.gentraceback (GOROOT/src/runtime/traceback.go:334)
==14930==    by 0x4AA4D2: runtime.copystack (GOROOT/src/runtime/stack.go:888)
==14930==    by 0x4AA79E: runtime.newstack (GOROOT/src/runtime/stack.go:1043)
==14930==    by 0x4BE9C3: runtime.morestack (src/runtime/asm_amd64.s:449)
==14930==    by 0x4BE7A7: runtime.rt0_go (src/runtime/asm_amd64.s:220)
==14930== 
==14930== Thread 1:
==14930== Invalid read of size 32
==14930==    at 0x46095E: indexbytebody (src/internal/bytealg/indexbyte_amd64.s:124)
==14930==  Address 0x5ed8410 is 0 bytes inside a block of size 4 alloc'd
==14930==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x5971489: strdup (strdup.c:42)
==14930==    by 0x4028BE: main (test_router.c:25)
==14930== 
==14930== Conditional jump or move depends on uninitialised value(s)
==14930==    at 0x6A02CC: main.Go_golang (bridge.go:27)
==14930== 
==14930== 
==14930== HEAP SUMMARY:
==14930==     in use at exit: 74,549 bytes in 10 blocks
==14930==   total heap usage: 27 allocs, 17 frees, 100,674 bytes allocated
==14930== 
==14930== 4 bytes in 1 blocks are definitely lost in loss record 1 of 10
==14930==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x5971489: strdup (strdup.c:42)
==14930==    by 0x4028BE: main (test_router.c:25)
==14930== 
==14930== 4 bytes in 1 blocks are definitely lost in loss record 2 of 10
==14930==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x6A130F: _cgo_62c296287df1_Cfunc__Cmalloc (_cgo_export.c:50)
==14930==    by 0x4C00F7: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14930==    by 0x1F: ???
==14930== 
==14930== 13 bytes in 1 blocks are definitely lost in loss record 3 of 10
==14930==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x5971489: strdup (strdup.c:42)
==14930==    by 0x4028AB: main (test_router.c:24)
==14930== 
==14930== 304 bytes in 1 blocks are possibly lost in loss record 4 of 10
==14930==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14930==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14930==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14930==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14930==    by 0x6A160D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14930==    by 0x6A157F: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14930==    by 0x4BE606: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14930==    by 0x6A224C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14930==    by 0x59067BE: (below main) (libc-start.c:247)
==14930== 
==14930== 304 bytes in 1 blocks are possibly lost in loss record 5 of 10
==14930==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14930==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14930==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14930==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14930==    by 0x6A160D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14930==    by 0x6A196D: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14930==    by 0x6A1EFB: x_cgo_thread_start (gcc_util.c:23)
==14930==    by 0x4C0136: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14930==    by 0x6AC5E1F: ???
==14930==    by 0x497B12: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14930==    by 0x4BD537: runtime.main.func1 (GOROOT/src/runtime/proc.go:134)
==14930==    by 0x4BE902: runtime.systemstack (src/runtime/asm_amd64.s:370)
==14930==    by 0x4968FF: ??? (<autogenerated>:1)
==14930== 
==14930== 304 bytes in 1 blocks are possibly lost in loss record 6 of 10
==14930==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14930==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14930==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14930==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14930==    by 0x6A160D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14930==    by 0x6A196D: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14930==    by 0x6A1EFB: x_cgo_thread_start (gcc_util.c:23)
==14930==    by 0x4C0136: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14930==    by 0x6AC5D6F: ???
==14930==    by 0x497B12: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14930==    by 0x49809B: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14930==    by 0x49C2D7: runtime.newproc1 (GOROOT/src/runtime/proc.go:1953)
==14930==    by 0x4BDC20: runtime.newproc.func1 (GOROOT/src/runtime/proc.go:3381)
==14930== 
==14930== 304 bytes in 1 blocks are possibly lost in loss record 7 of 10
==14930==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14930==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14930==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14930==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14930==    by 0x6A160D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14930==    by 0x6A196D: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14930==    by 0x6A1EFB: x_cgo_thread_start (gcc_util.c:23)
==14930==    by 0x4C0136: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14930==    by 0x97831F: ???
==14930==    by 0x497B12: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14930==    by 0x49809B: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14930==    by 0x4981D3: runtime.handoffp (GOROOT/src/runtime/proc.go:1896)
==14930==    by 0x4985B5: runtime.stoplockedm (GOROOT/src/runtime/proc.go:1967)
==14930== 
==14930== 304 bytes in 1 blocks are possibly lost in loss record 8 of 10
==14930==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14930==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14930==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14930==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14930==    by 0x6A160D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14930==    by 0x6A196D: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14930==    by 0x6A1EFB: x_cgo_thread_start (gcc_util.c:23)
==14930==    by 0x4C0136: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14930==    by 0x97831F: ???
==14930==    by 0x497B12: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14930==    by 0x49809B: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14930==    by 0x498454: runtime.handoffp (GOROOT/src/runtime/proc.go:1907)
==14930==    by 0x4985B5: runtime.stoplockedm (GOROOT/src/runtime/proc.go:1967)
==14930== 
==14930== 304 bytes in 1 blocks are possibly lost in loss record 9 of 10
==14930==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14930==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14930==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14930==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14930==    by 0x6A160D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14930==    by 0x6A196D: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14930==    by 0x6A1EFB: x_cgo_thread_start (gcc_util.c:23)
==14930==    by 0x4C00F7: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14930==    by 0x6AC5EAF: ???
==14930==    by 0x4BDBA2: runtime.malg.func1 (GOROOT/src/runtime/proc.go:3358)
==14930==    by 0x4BE902: runtime.systemstack (src/runtime/asm_amd64.s:370)
==14930==    by 0x4968FF: ??? (<autogenerated>:1)
==14930==    by 0x4BE7A7: runtime.rt0_go (src/runtime/asm_amd64.s:220)
==14930== 
==14930== 72,704 bytes in 1 blocks are still reachable in loss record 10 of 10
==14930==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14930==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14930==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14930==    by 0x40107DA: call_init (dl-init.c:30)
==14930==    by 0x40107DA: _dl_init (dl-init.c:120)
==14930==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14930== 
==14930== LEAK SUMMARY:
==14930==    definitely lost: 21 bytes in 3 blocks
==14930==    indirectly lost: 0 bytes in 0 blocks
==14930==      possibly lost: 1,824 bytes in 6 blocks
==14930==    still reachable: 72,704 bytes in 1 blocks
==14930==         suppressed: 0 bytes in 0 blocks
==14930== 
==14930== For counts of detected and suppressed errors, rerun with: -v
==14930== Use --track-origins=yes to see where uninitialised values come from
==14930== ERROR SUMMARY: 14 errors from 12 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14979== Memcheck, a memory error detector
==14979== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14979== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14979== Command: main/router/tests/tests
==14979== 
Module go_example choosen for /example_mod==14979== Warning: set address range perms: large range [0xb2c7000, 0x2b2c7000) (noaccess)
==14979== Warning: client switching stacks?  SP change: 0x6ac5df0 --> 0xc0000387d8
==14979==          to suppress, use: --max-stackframe=824521992680 or greater
==14979== Warning: client switching stacks?  SP change: 0xc000038780 --> 0x6ac5ec0
==14979==          to suppress, use: --max-stackframe=824521992384 or greater

==14979== Warning: client switching stacks?  SP change: 0x6ac5ec0 --> 0xc000038780
==14979==          to suppress, use: --max-stackframe=824521992384 or greater
==14979==          further instances of this message will not be shown.
==14979== Thread 2:
==14979== Conditional jump or move depends on uninitialised value(s)
==14979==    at 0x4AA6C9: runtime.adjustframe (GOROOT/src/runtime/stack.go:545)
==14979==    by 0x4B5711: runtime.gentraceback (GOROOT/src/runtime/traceback.go:334)
==14979==    by 0x4AAF32: runtime.copystack (GOROOT/src/runtime/stack.go:888)
==14979==    by 0x4AB1FE: runtime.newstack (GOROOT/src/runtime/stack.go:1043)
==14979==    by 0x4BF423: runtime.morestack (src/runtime/asm_amd64.s:449)
==14979==    by 0x4BF207: runtime.rt0_go (src/runtime/asm_amd64.s:220)
==14979== 
Match succeeded at offset 0
Found remaining substring -  2: date
Going with - date
Module go_example choosen for /example_mod/date
No handler found for 404xxx
No handler found for 404xxx
==14979== 
==14979== HEAP SUMMARY:
==14979==     in use at exit: 74,534 bytes in 9 blocks
==14979==   total heap usage: 61 allocs, 52 frees, 203,228 bytes allocated
==14979== 
==14979== Thread 1:
==14979== 2 bytes in 1 blocks are definitely lost in loss record 1 of 9
==14979==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x6A1D6F: _cgo_62c296287df1_Cfunc__Cmalloc (_cgo_export.c:50)
==14979==    by 0x4C0B57: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14979==    by 0x403E407: ???
==14979==    by 0xF: ???
==14979==    by 0x7655DF: ??? (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14979==    by 0x7655DF: ??? (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14979==    by 0xC00004A617: ???
==14979==    by 0x6EF: ???
==14979==    by 0xC0000005FF: ???
==14979==    by 0x49735F: ??? (<autogenerated>:1)
==14979==    by 0xFFEFFF59F: ???
==14979== 
==14979== 4 bytes in 1 blocks are definitely lost in loss record 2 of 9
==14979==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x6A1D6F: _cgo_62c296287df1_Cfunc__Cmalloc (_cgo_export.c:50)
==14979==    by 0x4C0B57: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14979==    by 0x1F: ???
==14979== 
==14979== 304 bytes in 1 blocks are possibly lost in loss record 3 of 9
==14979==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14979==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14979==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14979==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14979==    by 0x6A206D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14979==    by 0x6A1FDF: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14979==    by 0x4BF066: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14979==    by 0x6A2CAC: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14979==    by 0x59067BE: (below main) (libc-start.c:247)
==14979== 
==14979== 304 bytes in 1 blocks are possibly lost in loss record 4 of 9
==14979==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14979==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14979==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14979==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14979==    by 0x6A206D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14979==    by 0x6A23CD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14979==    by 0x6A295B: x_cgo_thread_start (gcc_util.c:23)
==14979==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14979==    by 0x6AC5E1F: ???
==14979==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14979==    by 0x4BDF97: runtime.main.func1 (GOROOT/src/runtime/proc.go:134)
==14979==    by 0x4BF362: runtime.systemstack (src/runtime/asm_amd64.s:370)
==14979==    by 0x49735F: ??? (<autogenerated>:1)
==14979== 
==14979== 304 bytes in 1 blocks are possibly lost in loss record 5 of 9
==14979==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14979==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14979==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14979==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14979==    by 0x6A206D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14979==    by 0x6A23CD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14979==    by 0x6A295B: x_cgo_thread_start (gcc_util.c:23)
==14979==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14979==    by 0x6AC5D6F: ???
==14979==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14979==    by 0x498AFB: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14979==    by 0x49CD37: runtime.newproc1 (GOROOT/src/runtime/proc.go:1953)
==14979==    by 0x4BE680: runtime.newproc.func1 (GOROOT/src/runtime/proc.go:3381)
==14979== 
==14979== 304 bytes in 1 blocks are possibly lost in loss record 6 of 9
==14979==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14979==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14979==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14979==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14979==    by 0x6A206D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14979==    by 0x6A23CD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14979==    by 0x6A295B: x_cgo_thread_start (gcc_util.c:23)
==14979==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14979==    by 0x6AC5B4F: ???
==14979==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14979==    by 0x498AFB: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14979==    by 0x498C33: runtime.handoffp (GOROOT/src/runtime/proc.go:1896)
==14979==    by 0x499015: runtime.stoplockedm (GOROOT/src/runtime/proc.go:1967)
==14979== 
==14979== 304 bytes in 1 blocks are possibly lost in loss record 7 of 9
==14979==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14979==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14979==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14979==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14979==    by 0x6A206D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14979==    by 0x6A23CD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14979==    by 0x6A295B: x_cgo_thread_start (gcc_util.c:23)
==14979==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14979==    by 0x97931F: ???
==14979==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14979==    by 0x498AFB: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14979==    by 0x498C33: runtime.handoffp (GOROOT/src/runtime/proc.go:1896)
==14979==    by 0x499015: runtime.stoplockedm (GOROOT/src/runtime/proc.go:1967)
==14979== 
==14979== 304 bytes in 1 blocks are possibly lost in loss record 8 of 9
==14979==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14979==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14979==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14979==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14979==    by 0x6A206D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14979==    by 0x6A23CD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14979==    by 0x6A295B: x_cgo_thread_start (gcc_util.c:23)
==14979==    by 0x4C0B57: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14979==    by 0x6AC5EAF: ???
==14979==    by 0x4BE602: runtime.malg.func1 (GOROOT/src/runtime/proc.go:3358)
==14979==    by 0x4BF362: runtime.systemstack (src/runtime/asm_amd64.s:370)
==14979==    by 0x49735F: ??? (<autogenerated>:1)
==14979==    by 0x4BF207: runtime.rt0_go (src/runtime/asm_amd64.s:220)
==14979== 
==14979== 72,704 bytes in 1 blocks are still reachable in loss record 9 of 9
==14979==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14979==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14979==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14979==    by 0x40107DA: call_init (dl-init.c:30)
==14979==    by 0x40107DA: _dl_init (dl-init.c:120)
==14979==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14979== 
==14979== LEAK SUMMARY:
==14979==    definitely lost: 6 bytes in 2 blocks
==14979==    indirectly lost: 0 bytes in 0 blocks
==14979==      possibly lost: 1,824 bytes in 6 blocks
==14979==    still reachable: 72,704 bytes in 1 blocks
==14979==         suppressed: 0 bytes in 0 blocks
==14979== 
==14979== For counts of detected and suppressed errors, rerun with: -v
==14979== Use --track-origins=yes to see where uninitialised values come from
==14979== ERROR SUMMARY: 11 errors from 9 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/router/tests:tests
-----------------------------------------------------------------------------
==14926== Memcheck, a memory error detector
==14926== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14926== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14926== Command: main/router/tests/tests
==14926== 
Module go_example choosen for /example_mod==14926== Warning: set address range perms: large range [0xb2c7000, 0x2b2c7000) (noaccess)
==14926== Warning: client switching stacks?  SP change: 0x6ac5df0 --> 0xc0000387d8
==14926==          to suppress, use: --max-stackframe=824521992680 or greater
==14926== Warning: client switching stacks?  SP change: 0xc000038780 --> 0x6ac5ec0
==14926==          to suppress, use: --max-stackframe=824521992384 or greater

==14926== Warning: client switching stacks?  SP change: 0x6ac5ec0 --> 0xc000038780
==14926==          to suppress, use: --max-stackframe=824521992384 or greater
==14926==          further instances of this message will not be shown.
==14926== Thread 2:
==14926== Conditional jump or move depends on uninitialised value(s)
==14926==    at 0x4AA6C9: runtime.adjustframe (GOROOT/src/runtime/stack.go:545)
==14926==    by 0x4B5711: runtime.gentraceback (GOROOT/src/runtime/traceback.go:334)
==14926==    by 0x4AAF32: runtime.copystack (GOROOT/src/runtime/stack.go:888)
==14926==    by 0x4AB1FE: runtime.newstack (GOROOT/src/runtime/stack.go:1043)
==14926==    by 0x4BF423: runtime.morestack (src/runtime/asm_amd64.s:449)
==14926==    by 0x4BF207: runtime.rt0_go (src/runtime/asm_amd64.s:220)
==14926== 
Match succeeded at offset 0
Found remaining substring -  2: date
Going with - date
Module go_example choosen for /example_mod/date
No handler found for 404xxx
No handler found for 404xxx
==14926== 
==14926== HEAP SUMMARY:
==14926==     in use at exit: 74,534 bytes in 9 blocks
==14926==   total heap usage: 61 allocs, 52 frees, 203,228 bytes allocated
==14926== 
==14926== Thread 1:
==14926== 2 bytes in 1 blocks are definitely lost in loss record 1 of 9
==14926==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x6A1D5F: _cgo_62c296287df1_Cfunc__Cmalloc (_cgo_export.c:50)
==14926==    by 0x4C0B57: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14926==    by 0x403D05F: ???
==14926==    by 0xF: ???
==14926==    by 0x76553F: ??? (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14926==    by 0x76553F: ??? (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14926==    by 0xC00004A7A7: ???
==14926==    by 0x6EF: ???
==14926==    by 0xC0000005FF: ???
==14926==    by 0x49735F: ??? (<autogenerated>:1)
==14926==    by 0xFFEFFF58F: ???
==14926== 
==14926== 4 bytes in 1 blocks are definitely lost in loss record 2 of 9
==14926==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x6A1D5F: _cgo_62c296287df1_Cfunc__Cmalloc (_cgo_export.c:50)
==14926==    by 0x4C0B57: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14926==    by 0x1F: ???
==14926== 
==14926== 304 bytes in 1 blocks are possibly lost in loss record 3 of 9
==14926==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14926==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14926==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14926==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14926==    by 0x6A205D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14926==    by 0x6A1FCF: x_cgo_sys_thread_create (gcc_libinit.c:27)
==14926==    by 0x4BF066: _rt0_amd64_lib (src/runtime/asm_amd64.s:56)
==14926==    by 0x6A2C9C: __libc_csu_init (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/router/tests/tests)
==14926==    by 0x59067BE: (below main) (libc-start.c:247)
==14926== 
==14926== 304 bytes in 1 blocks are possibly lost in loss record 4 of 9
==14926==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14926==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14926==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14926==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14926==    by 0x6A205D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14926==    by 0x6A23BD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14926==    by 0x6A294B: x_cgo_thread_start (gcc_util.c:23)
==14926==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14926==    by 0x6AC5E1F: ???
==14926==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14926==    by 0x4BDF97: runtime.main.func1 (GOROOT/src/runtime/proc.go:134)
==14926==    by 0x4BF362: runtime.systemstack (src/runtime/asm_amd64.s:370)
==14926==    by 0x49735F: ??? (<autogenerated>:1)
==14926== 
==14926== 304 bytes in 1 blocks are possibly lost in loss record 5 of 9
==14926==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14926==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14926==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14926==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14926==    by 0x6A205D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14926==    by 0x6A23BD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14926==    by 0x6A294B: x_cgo_thread_start (gcc_util.c:23)
==14926==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14926==    by 0x6AC5D6F: ???
==14926==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14926==    by 0x498AFB: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14926==    by 0x49CD37: runtime.newproc1 (GOROOT/src/runtime/proc.go:1953)
==14926==    by 0x4BE680: runtime.newproc.func1 (GOROOT/src/runtime/proc.go:3381)
==14926== 
==14926== 304 bytes in 1 blocks are possibly lost in loss record 6 of 9
==14926==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14926==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14926==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14926==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14926==    by 0x6A205D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14926==    by 0x6A23BD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14926==    by 0x6A294B: x_cgo_thread_start (gcc_util.c:23)
==14926==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14926==    by 0x97931F: ???
==14926==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14926==    by 0x498AFB: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14926==    by 0x498C33: runtime.handoffp (GOROOT/src/runtime/proc.go:1896)
==14926==    by 0x499015: runtime.stoplockedm (GOROOT/src/runtime/proc.go:1967)
==14926== 
==14926== 304 bytes in 1 blocks are possibly lost in loss record 7 of 9
==14926==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14926==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14926==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14926==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14926==    by 0x6A205D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14926==    by 0x6A23BD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14926==    by 0x6A294B: x_cgo_thread_start (gcc_util.c:23)
==14926==    by 0x4C0B96: runtime.asmcgocall (src/runtime/asm_amd64.s:685)
==14926==    by 0x97931F: ???
==14926==    by 0x498572: runtime.newm (GOROOT/src/runtime/proc.go:1732)
==14926==    by 0x498AFB: runtime.startm (GOROOT/src/runtime/proc.go:1869)
==14926==    by 0x498EB4: runtime.handoffp (GOROOT/src/runtime/proc.go:1907)
==14926==    by 0x499015: runtime.stoplockedm (GOROOT/src/runtime/proc.go:1967)
==14926== 
==14926== 304 bytes in 1 blocks are possibly lost in loss record 8 of 9
==14926==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x40138B4: allocate_dtv (dl-tls.c:322)
==14926==    by 0x40138B4: _dl_allocate_tls (dl-tls.c:539)
==14926==    by 0x56D126E: allocate_stack (allocatestack.c:588)
==14926==    by 0x56D126E: pthread_create@@GLIBC_2.2.5 (pthread_create.c:539)
==14926==    by 0x6A205D: _cgo_try_pthread_create (gcc_libinit.c:100)
==14926==    by 0x6A23BD: _cgo_sys_thread_start (gcc_linux_amd64.c:73)
==14926==    by 0x6A294B: x_cgo_thread_start (gcc_util.c:23)
==14926==    by 0x4C0B57: runtime.asmcgocall (src/runtime/asm_amd64.s:655)
==14926==    by 0x6AC5EAF: ???
==14926==    by 0x4BE602: runtime.malg.func1 (GOROOT/src/runtime/proc.go:3358)
==14926==    by 0x4BF362: runtime.systemstack (src/runtime/asm_amd64.s:370)
==14926==    by 0x49735F: ??? (<autogenerated>:1)
==14926==    by 0x4BF207: runtime.rt0_go (src/runtime/asm_amd64.s:220)
==14926== 
==14926== 72,704 bytes in 1 blocks are still reachable in loss record 9 of 9
==14926==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14926==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14926==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14926==    by 0x40107DA: call_init (dl-init.c:30)
==14926==    by 0x40107DA: _dl_init (dl-init.c:120)
==14926==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14926== 
==14926== LEAK SUMMARY:
==14926==    definitely lost: 6 bytes in 2 blocks
==14926==    indirectly lost: 0 bytes in 0 blocks
==14926==      possibly lost: 1,824 bytes in 6 blocks
==14926==    still reachable: 72,704 bytes in 1 blocks
==14926==         suppressed: 0 bytes in 0 blocks
==14926== 
==14926== For counts of detected and suppressed errors, rerun with: -v
==14926== Use --track-origins=yes to see where uninitialised values come from
==14926== ERROR SUMMARY: 11 errors from 9 contexts (suppressed: 0 from 0)
```
