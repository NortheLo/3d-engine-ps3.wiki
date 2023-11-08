Either the internal rpcs3 debugger is good enough, but one can also connect with gdb to rpcs3.  
It does need a multiarch version of gdb, because unfortunately the one from the toolchain does not work as it seems.  
Steps: 
RHEL``gdb`` or Debian ``gdb-multiarch`` 
``set arch powerpc:common``
``target remote localhost:2345`` 