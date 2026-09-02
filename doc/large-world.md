# Large world support

This tree is tbaMUD with two deliberate differences.  The virtual and real
number types are 32 bits wide instead of 16, and OLC permissions no longer
reserve zone numbers to stand for the social and help editors, since a world
this size can hold those zones.  Everything else — the stock world, the build,
the editors, the scripts — is the tbaMUD you already know.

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

Those are the type's limits.  In practice everything a builder types and
everything a world file holds passes through an `int` on its way in, so
2,147,483,647 is the working ceiling for a vnum and 21,474,836 for a zone
number — still thirty-two thousand times the old range.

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
and `.qst` are text and were always read as signed decimal.  Where a 16-bit
build wrote `65535` for "nothing" (an exit's key, a quest's reward or
prerequisite) the loader still reads it as nothing, under the same
`ACCEPT_LEGACY_NOWHERE` switch described below.

**A vnum of "nothing" is -1 to scripts now.**  A corpse, or any other object
with no prototype, used to answer `%obj.vnum%` with 65535, and the stock world
tested for exactly that in two places.  It answers -1 here, so `%obj.vnum(-1)%`
and `%obj.vnum% == -1` are the forms to use; a script that still says 65535
is comparing against a legal vnum.  The stock world in `lib/` is the tbaMUD
one apart from three files: `world/trg/30.trg` and `world/trg/201.trg`, for
this, and `text/help/help.hlp`, for the limits and the OLC permission change
described below.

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

## OLC permissions

Oasis used to keep a builder's permission in one number, the zone they may
edit, and reserved three zone numbers to mean something else: 999 for the
social editor, 888 for the help editor and 666 for everything.  That worked
because no 16-bit world could hold a zone above 655.  This one can, so the two
ideas are stored separately:

* `GET_OLC_ZONE(ch)` is the zone the builder may edit, or `NOWHERE`.
* `GET_OLC_GRANTS(ch)` holds the editors granted outside any zone, as the bits
  `AEDIT_PERMISSION`, `HEDIT_PERMISSION` and `ALL_PERMISSION`.  The names are
  the ones Oasis has always used; only their values and their home changed.

`can_edit_zone()` now takes only a real zone.  The two editors that are not
tied to a zone ask `can_use_editor()` instead, with the bit they need.  The
save list keys socials and help files on `NOWHERE`, since they belong to no
zone.

`set <player> olc` takes any mix of a zone number and grant names, applied in
order: a number sets the zone, a grant name adds that grant, `off` clears
everything.

```
set bob olc 30            zone 30
set bob olc 30 hedit      zone 30 and the help editor
set bob olc aedit         adds the social editor to whatever bob has
set bob olc all           every zone and every editor
set bob olc off           nothing
```

`stat` shows the same thing back: `OLC[30 aedit hedit]`, `OLC[All]`,
`OLC[OFF]`.

In the player file the zone is the `OlcZ` tag and the grants are the `OlcG`
tag, as names.  The old `Olc` tag is still read: 999, 888 and 666 become the
matching grant, anything else becomes the zone.  That is unambiguous because
no file written by a 16-bit build can hold a real zone at those numbers.  The
file is written back in the new form on the next save.

## If you want to check it yourself

Create a zone well above the old ceilings and boot:

```
zedit new 70000 7000000 7000099
```

That writes `lib/world/*/70000.*`, adds them to the index files, and the zone
loads on the next reboot as `Resetting #70000: New Zone (rooms 7000000-7000099)`.
