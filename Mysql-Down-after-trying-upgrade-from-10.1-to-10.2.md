As per mysql and kernel logs the system got out of memory

```mysqld[3199]: 2022-02-04 23:56:14 140479213750528 [Note] InnoDB: The InnoDB memory heap is disabled```
```mysqld[3199]: 2022-02-04 23:56:14 140479213750528 [Note] InnoDB: GCC builtin __atomic_thread_fence() is used for memory barrier```
```kernel: [ 1130.668752]  [<ffffffffa5d89f11>] ? out_of_memory+0x111/0x470```

When the customer initiated the MySQL upgrade call, the daemon was already in exited state. In order to resolve this:

1. Purge all MariaDB packages (please contact Backend team for details) 
1. Install MariaDB again: `apt install mariadb-...` 
1. After that restore the DBs: TBD

