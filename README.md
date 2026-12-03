# WH Rules data

Each bundle is a complete copy of the declarative rules snapshot for one rules family.
The standard bundle covers matched play by default. WCW 2026 contains the changes
for that event, already applied. Use one bundle for all data needed by a roster or game.

Start with [catalog.json](catalog.json). To follow the current standard bundle, read
`families.standard.currentBySchema["1"]` and find that tag in the family's `releases`.
For a tournament, start with its own family. For reproducible results, store the exact
tag and its `rulesetRef` with the roster or game. Use the release's manifest path for
the checked-out files or download its ZIP at `archive.url` and verify the published
SHA-256 before use. Local exports keep their ZIP under `archive.path`.
Dates in `effectiveFrom` and `effectiveTo` describe the source rules. Unknown dates
are null. The release's `publishedAt` records when this export became available.

A tag such as `wcw-2026-r1-s1-e1` identifies rules revision 1, schema 1, export revision 1.
A new accepted rules snapshot increments the family's rules revision. A packaging
correction increments its export revision. An incompatible JSON contract increments the
schema version. The catalog revision tracks changes to the catalog and its pointers.
The GW app data and MFM versions identify upstream sources. A WH Rules correction
can create a new rules revision while both upstream versions stay the same.
`baseRulesetRef` identifies the Standard snapshot behind a WCW export. A WCW ZIP
contains the complete result and can be imported on its own.

## Following updates

Read [GitHub Releases](https://github.com/wh-rules/wh-rules-data/releases) for
the update summary. Each new release identifies its family and tag. Its notes
compare the distributed files with the previous release in the same family.
Standard and tournament packages have separate histories.

For automated updates, read `catalog.json` on `main`, select your family's
`currentBySchema` pointer for the schema you support, and compare the tag with
your last successful import. Fetch the manifest and files at that tag, verify
the checksums, then switch to the new data after the import succeeds.
The catalog pointer advances after the archive has been published and verified.
To reproduce an existing roster, keep using its saved tag.

## Files

The [manifest schema](schemas/manifest.json) describes each snapshot's file inventory.
The [catalog schema](schemas/catalog.json) describes the index. File keys use the logical
paths from WH Rules, with `src/` removed. In the manifest, `files[key].path` is relative
to the bundle directory. `sha256` checks the exact distributed bytes. `sourceSha256`
checks the corresponding canonical JSON or the original bytes of an image.

| Old path under src/data | Path in a bundle |
| --- | --- |
| `basicRules.js`, `advancedRules.js`, `reference.js` | `data/basicRules.json`, `data/advancedRules.json`, `data/reference.json` |
| `factions/<slug>.js`, `factions/ru/<slug>.js` | `data/factions/<slug>.json`, `data/factions/ru/<slug>.json` |
| `datasheets/<slug>.js`, `datasheets/ru/<slug>.js` | `data/datasheets/<slug>.json`, `data/datasheets/ru/<slug>.json` |
| `roster/<slug>.js`, `ledBy/<slug>.js` | `data/roster/<slug>.json`, `data/ledBy/<slug>.json` |
| `mfm/<file>.js` | `data/mfm/<file>.json` |
| `missions.js`, `missionsRu.js` | `data/missions.json`, `data/missionsRu.json` |
| `crucible/*.json` (when present) | [`data/crucible/*.json`](#crucible-of-champions) |

JSON objects derived from JS modules contain their original declarative exports.
Read a default export at `payload.default`, and named exports by name.
JSON source files retain their original shapes. Faction extensions, borrowing,
wargear references and RU overlays retain their source relationships within the bundle.
Read the English base and the matching RU overlay where present. The snapshot does
not generate translations for fields that had none. Use `datasheetIds.json`,
`sourceIds.json` and `datasheetRenames.json` for source identity and history. Positional
wargear indices belong to their specific snapshot. Proxy designations are in the
snapshot's Legends data where present. Within this schema, game content and the
records available in a module can change between rules revisions.

`snapshots/` contains source roots and provenance. Rules diagrams and other snapshot
images use their original paths under `images/`. The manifest lists the two app QR
images omitted from the export. The bundle includes all declarative snapshot data.
Consumers implement their own rules processing, including any behaviors represented
by code in the WH Rules engine. Raw GW downloads and the application are outside the
data contract.

## Datasheet history and Legendary Proxies

Read `data/datasheetRenames.json` under the faction slug. A string moves the old
WH Rules datasheet ID to the named ID. A null means the old ID was retired with
no automatic replacement recorded. An absent key means this table records no move.
For current membership, check the faction's `data/datasheetIds.json` entry.
Names and IDs from other catalogs can require separate aliases.

Since Standard r3, five former Space Marine Sicaran datasheets share one Legends
datasheet, `sicaran`. To convert an older roster, select the main weapon that
corresponds to its former datasheet ID.

| Former ID | Main weapon on `sicaran` |
| --- | --- |
| `sicaran-battle-tank` | Herakles-pattern Autocannon (default) |
| `sicaran-arcus` | Arcus Multi-launcher |
| `sicaran-omega` | Omega Plasma Array |
| `sicaran-punisher` | Punisher Rotary Cannon |
| `sicaran-venator` | Venator Neutron Laser |

In `data/factionLegends.json`, each proxy row lists retired model names in
`legacy`. Its `id` identifies the target datasheet in that faction, and `use`
can also specify equipment. Some bundles include optional `legacyRefs` entries
with `name`, `faction` and `id` for verified historical WH Rules datasheets.
Match by name within the row. A missing reference means the historical ID has
not been verified. For inherited chapter proxies, the reference identifies the
historical datasheet in the source faction. For example, the Space Marines
`lieutenant-in-reiver-armour` maps to `lieutenant-in-phobos-armour`.

A verified historical ID can be absent from both `datasheetIds.json` and
`datasheetRenames.json` if its datasheet was retired before migration tracking
began. For example, in Standard and WCW 2026 r4, five Orks IDs fall into this
category. The proxy rows point `boomdakka-snazzwagon`, `kustom-boosta-blasta`,
`megatrakk-scrapjet` and `shokkjump-dragsta` to `warbuggies`, and `wurrboy` to
`weirdboy`. For proxy imports, use the matching row's `id` and `use` even
when its historical ID has no entry in the migration table.

## Reading the current or a pinned bundle

```python
import hashlib
import json
from pathlib import Path

root = Path(".")
catalog = json.loads((root / "catalog.json").read_bytes())
family = catalog["families"]["standard"]
tag = family["currentBySchema"]["1"]
# To reproduce an earlier roster or game, load its saved tag here.
release = next(entry for entry in family["releases"] if entry["tag"] == tag)
manifest_path = root / release["manifest"]["path"]
manifest_bytes = manifest_path.read_bytes()
assert hashlib.sha256(manifest_bytes).hexdigest() == release["manifest"]["sha256"]
manifest = json.loads(manifest_bytes)
record = manifest["files"]["data/datasheets/space-marines.js"]
payload = (manifest_path.parent / record["path"]).read_bytes()
assert hashlib.sha256(payload).hexdigest() == record["sha256"]
datasheets = json.loads(payload)["default"]
```

## Crucible of Champions

Crucible is an optional narrative supplement, first included in Standard r8 and
WCW 2026 r8 under schema 1. Detect support by looking for
`data/crucible/catalogue.json` in `manifest.files`. Earlier archives omit
the section. A client opening a roster pinned to an earlier archive should
preserve its saved choices if it cannot resolve the character.

Read all four files from the same archive.
`catalogue.json` provides faction archetypes, profiles, weapons, specialisms and
abilities. Keep the archetype and option identifiers when saving roster choices.
`rules.json` provides army limits, weapon pricing, faction inheritance and
restrictions, bodyguard aliases and localized summaries. Archetype overrides
include per-model choices, paired abilities, required weapon steps and pricing.
`abilityHints.json` maps the string form of a numeric ability ID to short
`en` and `ru` descriptions. Native abilities
carry their English text on the archetype. Look up their Russian text in
`nativeRu.json` using the ability name, or the archetype name for an unnamed ability.

Save this example as `read_crucible.py`. From the download directory, run
`python3 read_crucible.py standard-r8-s1-e1.zip` (or pass the WCW archive).
It prints the Hyperscientist’s native rule in English and Russian.

```python
import json
import sys
from zipfile import ZipFile

with ZipFile(sys.argv[1]) as bundle:
    manifest = json.loads(bundle.read("manifest.json"))
    files = manifest["files"]
    if "data/crucible/catalogue.json" not in files:
        raise SystemExit(f"{manifest['tag']} has no bundled Crucible data")

    def read(name):
        record = files[f"data/crucible/{name}.json"]
        return json.loads(bundle.read(record["path"]))

    heroes = read("catalogue")["necrons"]["archetypes"]
    hero = next(a for a in heroes if a["name"] == "Hyperscientist")
    russian = read("nativeRu")
    for ability in hero["nativeAbilities"]:
        print(ability["text"])
        print(russian[ability["name"] or hero["name"]])
```

A WH Rules saved build has `revision: 2` and uses
`<faction slug>/<numeric archetype id>` as its kind. Keep the numeric IDs as
integers large enough for unsigned 32-bit values. Its
`patron`, `spec`, `skills` and `arms` reference numeric option IDs. Zero denotes
an unselected patron or specialism. In a per-model archetype, `arms` belongs
to the first model and `otherArms` holds one ID list per remaining model.
An older build with no `otherArms` uses the first model's weapons for each
model. Each model’s weapons contribute to the unit’s price. For Tri-lobe Vectors,
`skills[i]` belongs to model `i`, and all three ability IDs must be distinct.
The Hyperscientist's `pairedAbilityGroup` permits either one ordinary ability
or two distinct abilities from that group.

Start the unit’s points at the archetype’s `pts`, then add the selected patron,
specialism and abilities’ `pts` once each (a missing value contributes zero).
For each model add its selected weapons’ `extraCost` values and a surcharge
for each weapon beyond `rules.includedWeapons`. The surcharge is
`archetype.extraWeaponCost` when present, otherwise `rules.extraWeaponCost`.
An explicit zero overrides the default.

Faction inheritance merges the parent's archetypes, specialisms, abilities and
weapons with the child's rows. Apply the child's excluded keywords afterwards.
An option's `archs` restricts eligible archetype IDs. A guard is an initial
hidden flag followed by ordered conditional replacements. Conditions name a
normalized keyword or choice, prefix it with `!` for negation, or combine
conditions in arrays starting with `and` or `or`. Weapon profiles provide
name, range, attacks, skill, strength, AP, damage and weapon abilities in order.

The underlying supplement is Games Workshop's *The Maelstrom: Lair of the
Tyrant*, Crucible of Champions (10th edition). Catalogue IDs and choice
conditions come from the project's BSData 10th-edition import. English native
abilities combine that import with the project's book transcriptions. The
Russian native texts and localized ability summaries are project overlays.
Bodyguard aliases adapt the book's unit names to this ruleset's datasheets.
