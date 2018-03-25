If in doubt of unexplained errors, always do a full rebuild rather than incremental.

```

    Unless you explicitly wrote code that depends on member variable ordering (eg. pointer manipulation of the structures to find members) then the order will never matter.

    The fact that changing the ordering causes a behavior change implies one of 3 things:

    1) You need to do a full re-compile, because the build system messed up the incremental build. It happens, not that often but it does.

    2) You do have code that depends on the ordering. (eg you're doing something like (GameAdd *) (some_pointer) and that pointer doesn't really point to a GameAdd structure. Or you're doing some horrible pointer manipulation like int *turn_last_checked_for_gold = (int *)((char *) game_add_instance) + 10;)

    3) You have an access-out-of-bounds problem. For instance, if your CREATURE_TYPES_MAX is 10 and you set creature_stats[12] = new_stats, then you stomped over data inside one of your structures. The end effect of this is only visible when you access that now garbage member. By changing the order of member variables you're changing which thing gets turned to garbage.

```