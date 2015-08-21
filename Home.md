## Motivation for developing ScratchABit
(Informal-style, posts on forums/mailing lists.)

* http://lists.osuosl.org/pipermail/replicant/Week-of-Mon-20150413/000700.html ([mirror](http://replicant.osuosl.narkive.com/2OI1L8kR/a-crowdfunding-campaign-to-build-a-free-baseband#post18))
* http://www.kosagi.com/forums/viewtopic.php?id=189

## Roadmap

* 0.9: Save DB as YAML file #3.
* 1.0: Switch to https://github.com/pfalcon/picotui to enable decent UI.

## DB Migration

ScratchABit may update saved state ("DB") format between different versions. [[DBMigration]] discusses how to migrate database.

## Related projects

### Instruction semantics and its evaluation

* https://github.com/bdcht/amoco - Pure Python, symbolic evaluation, seems to have good formal base, not everything in docs is clear thus ;-)
* https://github.com/feliam/pysymemu - "An intel 64 symbolic emulator"
