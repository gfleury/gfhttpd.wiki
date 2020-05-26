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
