# Preservation Plan

## Preservation goal
Maximize the chance that the collection remains understandable, authentic, and reconstructable across changes in platforms, vendors, storage media, and web technology. No digital system can promise survival for 100,000 years.

## Content hierarchy
1. Master original: unchanged source files, images, scans, and verbatim text.
2. Normalized archival record: UTF-8 text/Markdown plus JSON metadata and provenance.
3. Public access copy: generated HTML pages and PDF reading copies.
4. Website: replaceable interface generated from the archival records.

## Redundancy
Maintain multiple independent copies: local offline storage, a second physical location, and a reputable remote storage provider. Periodically test restoration, not merely backup completion.

## Integrity
Create SHA-256 checksums for every preservation file. Recompute on a schedule and investigate mismatches. Keep dated manifests and logs.

## Web capture
Submit important public pages to the Internet Archive's Save Page Now service and retain returned archive URLs. Save Page Now captures a submitted page, not a guarantee of recurring crawling or complete site capture. Keep independent exports regardless.

## Format migration
Prefer UTF-8 TXT, Markdown, JSON, CSV, HTML, and widely documented image formats. Keep original source formats as well. Review formats and storage media periodically and migrate when risk increases.

## Provenance
For every item, record: stable ID, title as supplied, date and date confidence, author credit, source location, source type, transcription status, original text, edited reading text (if any), rights note, and checksum of preservation master.

## Public/private boundary
Only deliberately approved public works belong in the public repository. Private correspondence, personal identifiers, account data, and unpublished sensitive material stay out of the public site.
