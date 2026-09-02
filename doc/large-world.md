# Large world support

This tree is tbaMUD with one deliberate difference: the virtual and real number
types are 32 bits wide instead of 16.  Everything else — the stock world, the
build, OLC, the scripts, the player file format — is the tbaMUD you already
know.

## What the limit used to be

`IDXTYPE` in `src/structs.h` is the single type behind `room_vnum`, `obj_vnum`,
`mob_vnum`, `zone_vnum`, `shop_vnum`, `trig_vnum` and `qst_vnum`, and behind the
matching `*_rnum` types.  It was an `unsigned short`, so:

| | old | now |
|---|---|---|
| Highest vnum of any kind | 65,534 | 4,294,967,294 |
| Highest zone `zedit new` would create | 655 | 42,949,671 |
| Highest vnum the world loader would read | 99,998 | no separate limit |

Three separate ceilings, all of which had to move together.  The type gave
65,534; `create_new_zone()` refused any zone above 655 because zone 656 would
start at vnum 65,600; and `discrete_load()` stopped reading a world file at
`#99999` regardless of the type.

## What the limit is now

`IDXTYPE` is an `unsigned int`.  `MAX_VNUM` is one below it, because the top of
the range is the nil sentinel (`NOWHERE`, `NOTHING`, `NOBODY`, `NOFLAG` — all
the same value).  The stock world uses zones 0–654 and has plenty of room above
it.

Signedness is unchanged: `CIRCLE_UNSIGNED_INDEX` still selects between an
unsigned index type (the default, sentinel at the top of the range) and a signed
one (sentinel at -1).  Both branches are 32 bits now.

## What this costs

Rooms, objects, mobs and characters each carry a handful of index fields, so
each grows by a few bytes.  On the stock world the resident set grows by well
under a megabyte.  A world large enough to need the new range will of course
cost more, but the per-record overhead is the same few bytes.

## Compatibility

**World files load unchanged.**  `.wld`, `.mob`, `.obj`, `.zon`, `.shp`, `.trg`
and `.qst` are text and were always read as signed decimal.  The stock world in
`lib/` is byte-for-byte the tbaMUD one.

**Player files and rent files load unchanged.**  These are ASCII.  A build with
a 16-bit index type wrote the nil sentinel into them as `65535`, so readers here
still accept `65535` as "no such thing" alongside `-1`, and writers now emit
`-1`.  That is what `ACCEPT_LEGACY_NOWHERE` in `src/structs.h` controls.  Leave
it on if this tree is taking over an existing player base.  Turn it off in a
world that never had one, and vnum 65535 becomes an ordinary vnum again — with
it on, 65535 cannot be used as a real room, object or mob.

**The house control file converts itself.**  `lib/etc/hcontrol` is a raw
`fwrite` of `struct house_control_rec`, which holds two room vnums, so widening
them changed the record layout.  A file written since the widening starts with
the line `tbaMUD hcontrol 2`; one that does not is read in the old layout,
logged as converted at boot, and saved back in the new one.  Nothing has to be
rebuilt by hand.

**Legacy binary converters still work.**  `plrtoascii` and `hcontrol build`
read structures written by old 16-bit builds.  Those structures are pinned to
the width the files were written at, so the converters are unaffected by the
widening.

**`#99999` is no longer an end-of-file marker.**  Some hand-written area files
end on `#99999` instead of `$`.  The loader used to stop there; it now treats
99999 as an ordinary vnum, tries to read a record, and exits with a format error
naming the file.  Terminate world files with `$`, which is and always was the
documented marker.  No stock world file ends on `#99999`.

## If you want to check it yourself

Create a zone well above the old ceilings and boot:

```
zedit new 70000 7000000 7000099
```

That writes `lib/world/*/70000.*`, adds them to the index files, and the zone
loads on the next reboot as `Resetting #70000: New Zone (rooms 7000000-7000099)`.
