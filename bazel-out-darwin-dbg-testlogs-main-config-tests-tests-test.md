```
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //main/config/tests:tests
-----------------------------------------------------------------------------
==58448== Memcheck, a memory error detector
==58448== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==58448== Using Valgrind-3.16.0.GIT and LibVEX; rerun with -h for copyright info
==58448== Command: main/config/tests/tests
==58448== 
--58448-- run: /usr/bin/dsymutil "main/config/tests/tests"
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
==58448== Conditional jump or move depends on uninitialised value(s)
==58448==    at 0x1013E56E1: _platform_strnlen (in /usr/lib/system/libsystem_platform.dylib)
==58448==    by 0x101199882: __vfprintf (in /usr/lib/system/libsystem_c.dylib)
==58448==    by 0x1011BFAD2: __v2printf (in /usr/lib/system/libsystem_c.dylib)
==58448==    by 0x1011981E0: _vdprintf (in /usr/lib/system/libsystem_c.dylib)
==58448==    by 0x100049AFA: log_log (log.c:115)
==58448==    by 0x100004CAF: conf_load (config.c:200)
==58448==    by 0x1000025F0: test_load_conf (test_config.c:56)
==58448==    by 0x100003D3B: main (test_config.c:278)
==58448== 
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
==58448== 
==58448== HEAP SUMMARY:
==58448==     in use at exit: 237,197 bytes in 530 blocks
==58448==   total heap usage: 634 allocs, 104 frees, 466,912 bytes allocated
==58448== 
==58448== LEAK SUMMARY:
==58448==    definitely lost: 0 bytes in 0 blocks
==58448==    indirectly lost: 0 bytes in 0 blocks
==58448==      possibly lost: 0 bytes in 0 blocks
==58448==    still reachable: 0 bytes in 0 blocks
==58448==         suppressed: 237,197 bytes in 530 blocks
==58448== 
==58448== Use --track-origins=yes to see where uninitialised values come from
==58448== For lists of detected and suppressed errors, rerun with: -s
==58448== ERROR SUMMARY: 6 errors from 1 contexts (suppressed: 110 from 99)
```
