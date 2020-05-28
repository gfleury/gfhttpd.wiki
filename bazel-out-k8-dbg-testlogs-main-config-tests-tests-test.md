```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==14350== Memcheck, a memory error detector
==14350== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14350== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14350== Command: main/config/tests/tests
==14350== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==14350== 
==14350== HEAP SUMMARY:
==14350==     in use at exit: 72,704 bytes in 1 blocks
==14350==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==14350== 
==14350== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==14350==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14350==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14350==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14350==    by 0x40107DA: call_init (dl-init.c:30)
==14350==    by 0x40107DA: _dl_init (dl-init.c:120)
==14350==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14350== 
==14350== LEAK SUMMARY:
==14350==    definitely lost: 0 bytes in 0 blocks
==14350==    indirectly lost: 0 bytes in 0 blocks
==14350==      possibly lost: 0 bytes in 0 blocks
==14350==    still reachable: 72,704 bytes in 1 blocks
==14350==         suppressed: 0 bytes in 0 blocks
==14350== 
==14350== For counts of detected and suppressed errors, rerun with: -v
==14350== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==15099== Memcheck, a memory error detector
==15099== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15099== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15099== Command: main/config/tests/tests
==15099== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==15099== 
==15099== HEAP SUMMARY:
==15099==     in use at exit: 72,704 bytes in 1 blocks
==15099==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==15099== 
==15099== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15099==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15099==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15099==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15099==    by 0x40107DA: call_init (dl-init.c:30)
==15099==    by 0x40107DA: _dl_init (dl-init.c:120)
==15099==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15099== 
==15099== LEAK SUMMARY:
==15099==    definitely lost: 0 bytes in 0 blocks
==15099==    indirectly lost: 0 bytes in 0 blocks
==15099==      possibly lost: 0 bytes in 0 blocks
==15099==    still reachable: 72,704 bytes in 1 blocks
==15099==         suppressed: 0 bytes in 0 blocks
==15099== 
==15099== For counts of detected and suppressed errors, rerun with: -v
==15099== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==15083== Memcheck, a memory error detector
==15083== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15083== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15083== Command: main/config/tests/tests
==15083== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==15083== 
==15083== HEAP SUMMARY:
==15083==     in use at exit: 72,704 bytes in 1 blocks
==15083==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==15083== 
==15083== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15083==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15083==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15083==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15083==    by 0x40107DA: call_init (dl-init.c:30)
==15083==    by 0x40107DA: _dl_init (dl-init.c:120)
==15083==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15083== 
==15083== LEAK SUMMARY:
==15083==    definitely lost: 0 bytes in 0 blocks
==15083==    indirectly lost: 0 bytes in 0 blocks
==15083==      possibly lost: 0 bytes in 0 blocks
==15083==    still reachable: 72,704 bytes in 1 blocks
==15083==         suppressed: 0 bytes in 0 blocks
==15083== 
==15083== For counts of detected and suppressed errors, rerun with: -v
==15083== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==15010== Memcheck, a memory error detector
==15010== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15010== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15010== Command: main/config/tests/tests
==15010== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==15010== 
==15010== HEAP SUMMARY:
==15010==     in use at exit: 72,704 bytes in 1 blocks
==15010==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==15010== 
==15010== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15010==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15010==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15010==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15010==    by 0x40107DA: call_init (dl-init.c:30)
==15010==    by 0x40107DA: _dl_init (dl-init.c:120)
==15010==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15010== 
==15010== LEAK SUMMARY:
==15010==    definitely lost: 0 bytes in 0 blocks
==15010==    indirectly lost: 0 bytes in 0 blocks
==15010==      possibly lost: 0 bytes in 0 blocks
==15010==    still reachable: 72,704 bytes in 1 blocks
==15010==         suppressed: 0 bytes in 0 blocks
==15010== 
==15010== For counts of detected and suppressed errors, rerun with: -v
==15010== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==15018== Memcheck, a memory error detector
==15018== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15018== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15018== Command: main/config/tests/tests
==15018== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==15018== 
==15018== HEAP SUMMARY:
==15018==     in use at exit: 72,704 bytes in 1 blocks
==15018==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==15018== 
==15018== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15018==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15018==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15018==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15018==    by 0x40107DA: call_init (dl-init.c:30)
==15018==    by 0x40107DA: _dl_init (dl-init.c:120)
==15018==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15018== 
==15018== LEAK SUMMARY:
==15018==    definitely lost: 0 bytes in 0 blocks
==15018==    indirectly lost: 0 bytes in 0 blocks
==15018==      possibly lost: 0 bytes in 0 blocks
==15018==    still reachable: 72,704 bytes in 1 blocks
==15018==         suppressed: 0 bytes in 0 blocks
==15018== 
==15018== For counts of detected and suppressed errors, rerun with: -v
==15018== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==14960== Memcheck, a memory error detector
==14960== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14960== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14960== Command: main/config/tests/tests
==14960== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==14960== 
==14960== HEAP SUMMARY:
==14960==     in use at exit: 72,704 bytes in 1 blocks
==14960==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==14960== 
==14960== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==14960==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14960==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14960==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14960==    by 0x40107DA: call_init (dl-init.c:30)
==14960==    by 0x40107DA: _dl_init (dl-init.c:120)
==14960==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14960== 
==14960== LEAK SUMMARY:
==14960==    definitely lost: 0 bytes in 0 blocks
==14960==    indirectly lost: 0 bytes in 0 blocks
==14960==      possibly lost: 0 bytes in 0 blocks
==14960==    still reachable: 72,704 bytes in 1 blocks
==14960==         suppressed: 0 bytes in 0 blocks
==14960== 
==14960== For counts of detected and suppressed errors, rerun with: -v
==14960== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==15014== Memcheck, a memory error detector
==15014== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15014== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15014== Command: main/config/tests/tests
==15014== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==15014== 
==15014== HEAP SUMMARY:
==15014==     in use at exit: 72,704 bytes in 1 blocks
==15014==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==15014== 
==15014== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15014==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15014==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15014==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15014==    by 0x40107DA: call_init (dl-init.c:30)
==15014==    by 0x40107DA: _dl_init (dl-init.c:120)
==15014==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15014== 
==15014== LEAK SUMMARY:
==15014==    definitely lost: 0 bytes in 0 blocks
==15014==    indirectly lost: 0 bytes in 0 blocks
==15014==      possibly lost: 0 bytes in 0 blocks
==15014==    still reachable: 72,704 bytes in 1 blocks
==15014==         suppressed: 0 bytes in 0 blocks
==15014== 
==15014== For counts of detected and suppressed errors, rerun with: -v
==15014== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==15015== Memcheck, a memory error detector
==15015== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15015== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15015== Command: main/config/tests/tests
==15015== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==15015== 
==15015== HEAP SUMMARY:
==15015==     in use at exit: 72,704 bytes in 1 blocks
==15015==   total heap usage: 157 allocs, 156 frees, 543,571 bytes allocated
==15015== 
==15015== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15015==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15015==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15015==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15015==    by 0x40107DA: call_init (dl-init.c:30)
==15015==    by 0x40107DA: _dl_init (dl-init.c:120)
==15015==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15015== 
==15015== LEAK SUMMARY:
==15015==    definitely lost: 0 bytes in 0 blocks
==15015==    indirectly lost: 0 bytes in 0 blocks
==15015==      possibly lost: 0 bytes in 0 blocks
==15015==    still reachable: 72,704 bytes in 1 blocks
==15015==         suppressed: 0 bytes in 0 blocks
==15015== 
==15015== For counts of detected and suppressed errors, rerun with: -v
==15015== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==14958== Memcheck, a memory error detector
==14958== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14958== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14958== Command: main/config/tests/tests
==14958== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==14958== 
==14958== HEAP SUMMARY:
==14958==     in use at exit: 72,704 bytes in 1 blocks
==14958==   total heap usage: 152 allocs, 151 frees, 543,131 bytes allocated
==14958== 
==14958== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==14958==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14958==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14958==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14958==    by 0x40107DA: call_init (dl-init.c:30)
==14958==    by 0x40107DA: _dl_init (dl-init.c:120)
==14958==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14958== 
==14958== LEAK SUMMARY:
==14958==    definitely lost: 0 bytes in 0 blocks
==14958==    indirectly lost: 0 bytes in 0 blocks
==14958==      possibly lost: 0 bytes in 0 blocks
==14958==    still reachable: 72,704 bytes in 1 blocks
==14958==         suppressed: 0 bytes in 0 blocks
==14958== 
==14958== For counts of detected and suppressed errors, rerun with: -v
==14958== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==14970== Memcheck, a memory error detector
==14970== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14970== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14970== Command: main/config/tests/tests
==14970== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==14970== 
==14970== HEAP SUMMARY:
==14970==     in use at exit: 72,704 bytes in 1 blocks
==14970==   total heap usage: 152 allocs, 151 frees, 543,131 bytes allocated
==14970== 
==14970== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==14970==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14970==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14970==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14970==    by 0x40107DA: call_init (dl-init.c:30)
==14970==    by 0x40107DA: _dl_init (dl-init.c:120)
==14970==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14970== 
==14970== LEAK SUMMARY:
==14970==    definitely lost: 0 bytes in 0 blocks
==14970==    indirectly lost: 0 bytes in 0 blocks
==14970==      possibly lost: 0 bytes in 0 blocks
==14970==    still reachable: 72,704 bytes in 1 blocks
==14970==         suppressed: 0 bytes in 0 blocks
==14970== 
==14970== For counts of detected and suppressed errors, rerun with: -v
==14970== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==15049== Memcheck, a memory error detector
==15049== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==15049== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==15049== Command: main/config/tests/tests
==15049== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
==15049== Conditional jump or move depends on uninitialised value(s)
==15049==    at 0x43DEE8: _pcre2_strlen_8 (pcre2_string_utils.c:212)
==15049==    by 0x408EC9: pcre2_compile_8 (pcre2_compile.c:9755)
==15049==    by 0x404F56: parse_regex (routes.c:17)
==15049==    by 0x4053B6: insert_route (routes.c:146)
==15049==    by 0x404BEC: locations_parser (config.c:123)
==15049==    by 0x404DB5: json_contains (config.c:39)
==15049==    by 0x404532: conf_load (config.c:217)
==15049==    by 0x40234F: test_load_conf (test_config.c:56)
==15049==    by 0x4035EB: main (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/config/tests/tests)
==15049== 
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==15049== 
==15049== HEAP SUMMARY:
==15049==     in use at exit: 72,704 bytes in 1 blocks
==15049==   total heap usage: 146 allocs, 145 frees, 543,100 bytes allocated
==15049== 
==15049== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==15049==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==15049==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==15049==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==15049==    by 0x40107DA: call_init (dl-init.c:30)
==15049==    by 0x40107DA: _dl_init (dl-init.c:120)
==15049==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==15049== 
==15049== LEAK SUMMARY:
==15049==    definitely lost: 0 bytes in 0 blocks
==15049==    indirectly lost: 0 bytes in 0 blocks
==15049==      possibly lost: 0 bytes in 0 blocks
==15049==    still reachable: 72,704 bytes in 1 blocks
==15049==         suppressed: 0 bytes in 0 blocks
==15049== 
==15049== For counts of detected and suppressed errors, rerun with: -v
==15049== Use --track-origins=yes to see where uninitialised values come from
==15049== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==14978== Memcheck, a memory error detector
==14978== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
==14978== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
==14978== Command: main/config/tests/tests
==14978== 
Match succeeded at offset 0
Found remaining substring -  2: test_regex
Going with - test_regex
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: whateverhappensthisshoudbetheonlyrest
Going with - whateverhappensthisshoudbetheonlyrest
Match succeeded at offset 0
Found remaining substring -  1: /phpmyadmin
Match succeeded at offset 0
Found remaining substring -  2: withslash
Going with - withslash
Match succeeded at offset 0
Found remaining substring -  2: withslash/
Going with - withslash/
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level
Going with - withslash/second_level
Match succeeded at offset 0
Found remaining substring -  2: withslash/second_level/
Going with - withslash/second_level/
Match succeeded at offset 0
Found remaining substring -  2: 
Going with - 
Match succeeded at offset 0
Found remaining substring -  2: ../
Going with - ../
Match succeeded at offset 0
Found remaining substring -  2: /here/
Going with - /here/
Match succeeded at offset 0
Found remaining substring -  2: _something_else/here/
Going with - _something_else/here/
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 147
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", modules: ["go_example", "unexistent_module"]}
Location is = /golang
Modules has 2 elements and is = ["go_example", "unexistent_module"]
==14978== Conditional jump or move depends on uninitialised value(s)
==14978==    at 0x43DEE8: _pcre2_strlen_8 (pcre2_string_utils.c:212)
==14978==    by 0x408EC9: pcre2_compile_8 (pcre2_compile.c:9755)
==14978==    by 0x404F56: parse_regex (routes.c:17)
==14978==    by 0x4053B6: insert_route (routes.c:146)
==14978==    by 0x404BEC: locations_parser (config.c:123)
==14978==    by 0x404DB5: json_contains (config.c:39)
==14978==    by 0x404532: conf_load (config.c:217)
==14978==    by 0x40234F: test_load_conf (test_config.c:56)
==14978==    by 0x4035EB: main (in /root/.cache/bazel/_bazel_root/8c069df52082beee3c95ca17836fb8e2/execroot/bazel_study/bazel-out/k8-dbg/bin/main/config/tests/tests)
==14978== 
Setting locations with [{location: "/golang", modules: ["go_example", "unexistent_module"]}]
EOF Config file
Config read: {listen_port: "file.pem",cert_file: "file.pem",key_file: "key.pem",locations:[{location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}]}, 150
Setting listen_port with file.pem
Setting cert_file with file.pem
Setting key_file with key.pem
Location with 2 objets * {location: "/golang", xxsmodules: ["go_example", "unexistent_module"]}
Location is = /golang
Failed to get modules or location for location /golang
Config read: {key_file: "key.pem",locations:[{location: "/golang", modules: ["go_example", "unexistent_module"]}]}, 101
Configuration item listen_port not found and it's required
==14978== 
==14978== HEAP SUMMARY:
==14978==     in use at exit: 72,704 bytes in 1 blocks
==14978==   total heap usage: 146 allocs, 145 frees, 543,100 bytes allocated
==14978== 
==14978== 72,704 bytes in 1 blocks are still reachable in loss record 1 of 1
==14978==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==14978==    by 0x4EC3EFF: ??? (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21)
==14978==    by 0x40106C9: call_init.part.0 (dl-init.c:72)
==14978==    by 0x40107DA: call_init (dl-init.c:30)
==14978==    by 0x40107DA: _dl_init (dl-init.c:120)
==14978==    by 0x4000C69: ??? (in /lib/x86_64-linux-gnu/ld-2.23.so)
==14978== 
==14978== LEAK SUMMARY:
==14978==    definitely lost: 0 bytes in 0 blocks
==14978==    indirectly lost: 0 bytes in 0 blocks
==14978==      possibly lost: 0 bytes in 0 blocks
==14978==    still reachable: 72,704 bytes in 1 blocks
==14978==         suppressed: 0 bytes in 0 blocks
==14978== 
==14978== For counts of detected and suppressed errors, rerun with: -v
==14978== Use --track-origins=yes to see where uninitialised values come from
==14978== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
```
