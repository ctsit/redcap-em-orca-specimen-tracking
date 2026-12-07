# user_story_background.md

The user stories herein describe the management of biospecimens for a research project we'll call _CURATE_.

## CURATE Project

The goal of CURATE is to provide phenotypic data, biospecimens, and biospecimen assay data to other studies who need it to confirm or refute their hypotheses. CURATE is a multi-site project wherein each site collects data and biospecimens to be aggregated in centralized repositories. Those data and biorepositories are managed by Enormous State University (ESU).

The staff at the CURATE Biorepository at ESU curate biospecimens, managing the specimens, their metadata, and assay results from tests on those biospecimens. They preserve the specimens and related data for use in research studies.

## CURATE Sites

At each CURATE site, staff collects, prepares, aliquots, labels and freezes biospecimens for temporary storage. Each specimen is an aliquot in a labeled tube. Each specimen has a unique specimen name printed on a label affixed to the tube. The label also encodes that specimen name in a QR code. The specimen names are often structured and include details about the research participant, collection event and specimen contents. The specimens are placed in boxes. A typical box is a 9 × 9 grid with 81 cells for 81 specimens from one or more research participants. Each box has a unique name. Once loaded with a batch of specimens, the box is placed in a freezer for temporary safekeeping.

The CURATE sites use ORCA Specimen Tracking (OST) to manage the metadata about the specimens and boxes. At a minimum, OST knows the name of each specimen and the coordinates it occupies in the box. OST knows the name of the box, its dimensions, and whether the box has been shipped. OST knows the name and status of the shipment. As OST is extensible, it can record other facts about the specimen, box and shipment. CURATE uses the extensibility to record details about the specimen collection and processing and extra details about shipment. These additional details provide the provenance CURATE needs to support the quality of their work and research product.

At Southern Network for Academic Clinical Care (SNACC), Dan manages the CURATE biospecimen shipments. At regular intervals, Dan ships one or more boxes of biospecimens from SNACC to the CURATE Biorepository at ESU. Dan records the shipping details. He includes a manifest of the contents of the boxes in the shipping container. The manifest is a report of the data already stored in OST.

## OST core fields and CURATE extensions

These stories distinguish what OST itself requires from what CURATE adds to its own OST projects. Any OST installation must define the core fields. CURATE's extensions are local choices, and OST must work without them.

### Core fields

OST requires these fields in its three projects today:

- **Box:** `record_id`, `box_name`, `box_size`, `box_status`, `shipment_record_id`
- **Specimen:** `record_id`, `specimen_name`, `box_record_id`, `box_position`
- **Shipment:** `record_id`, `shipment_name`, `shipment_status`

These stories propose four new optional fields:

- **Box:** `box_verified` (yes/no)
- **Specimen:** `specimen_verified` (yes/no)
- **Shipment:** `shipment_verified` (yes/no) and `shipment_object` (file upload, holding the JSON shipment object)

A project needs these fields only if it turns on a feature that uses them. Existing OST installations can upgrade without changing their projects.

### Optional features

Two module configuration settings turn on the features that use the optional fields. Both are off by default, so an upgraded OST behaves as it does today until an administrator turns one on.

- **_Enable receiving and verification_** turns on shipment import and the verified state for specimens, boxes and shipments: the verification buttons, columns and messages, and the verification marks set by moves and Rescan Box mode. It needs all four optional fields. Importing a shipment stores the imported shipment object in the new shipment record's `shipment_object` field.
- **_Save shipment object_** makes OST store the shipment object in the shipment record's `shipment_object` field each time the shipment is saved. That gives the shipment a permanent record of what was shipped. It needs `shipment_object` only.

OST builds the shipment object on demand from the data in its three projects. Neither setting is needed to attach the shipment object to the _Send Manifest_ email or to download it.

When an administrator turns on a setting, OST checks that the fields it needs exist and have the right type. If any are missing, OST names them and leaves the setting off. If a field goes missing later, for example because someone deleted it, OST turns off the feature that needs it, tells the user that the module configuration needs attention, and writes the problem to the external module log. The rest of OST keeps working.

Verification exists to support receiving specimens from other systems, such as a site's shipment or a migration of legacy data. A site that only enters specimens by hand may have no use for it. With _Enable receiving and verification_ off, OST never reads or writes the verification fields. Browsing, editing, orphans, Rescan Box mode, drag and drop and the change log all still work. They just leave verification alone.

With verification on, a specimen entered by hand, with the tube in hand, is verified by construction: OST sets its `specimen_verified` to "Yes" when it is saved. Only imported and migrated specimens and boxes start out unverified.

The CBR turns on both settings. SNACC turns on _Save shipment object_ only.

### CURATE extensions

CURATE adds these to its OST projects. The stories mark each one where it first appears.

- **Shipment date** and **tracking number** on the shipment record.
- **Provenance fields** about specimen collection and processing.
- **Specimen name components.** CURATE's `specimen_name_regex` extracts participant, visit and specimen type from structured specimen names. Other installations may have no components, or different ones.

## CURATE Biorepository

The CURATE Biorepository (CBR) at ESU is managed by the Biorepository Manager, Alice. Alice is responsible for the specimens stored in the biorepository's freezers. She receives and verifies shipments from the sites, chooses locations in the freezers to store new boxes, reviews freezer and box inventory, reviews migrated boxes, and pulls and ships specimens for studies and assay runs.

Alice often works with Bob, the informaticist. Bob has access to the data underlying the CBR's inventory and good informatics tools. Bob runs queries of the OST site data to audit the sites' biospecimen collection work. He also loads assay data coming from the labs. While Alice runs many of her queries in OST, she sometimes turns to Bob for more complex queries. Bob also audits changes made in OST with its change log (see `./user_story_change_log.md`).

### Historic hand-labeled specimens

One complexity at the CBR is a long history of specimens without QR codes. They have handwritten labels that identify the participant, visit and specimen type, but nothing more. There is no additional name component to distinguish one plasma specimen from another from the same participant and visit. To load these data from the spreadsheets and other systems into OST, Bob generated unique specimen names to satisfy OST's requirement. He loaded every migrated box and specimen as unverified. Yet, lacking QR codes, these specimens are harder to manage than the modern, QR-coded specimens. As these are cryotubes, they cannot be relabeled without thawing them. Thawing would diminish their value to research, so that will never happen.

Also, the records for these migrated specimens were derived from low-quality data about specimen counts. Flaws in the data forced Bob to overload several boxes with orphans. Bob and Alice know many of the box inventories are a lie, but it was a necessary lie to save Alice from a massive data entry task. They have agreed that she will need to review each migrated box, rearrange specimens in the box grid to match the physical box, orphan any specimens not in the box, mark the correct specimens as verified and ultimately delete the orphans that could not be verified.

OST needs to make these operations quick and easy. `./user_story_review_migrated_boxes.md` describes how.
