# Changelog

## unreleased

Updates for Zola 0.24.0.

## 2026-09-13

Updates for Zola 0.23.6.
The components now use implicit params.
It is recommended not to pass `page` and `config` when calling Linkita components.

Added `extra.date_attribute` and `extra.year_attribute` frontmatter variables for the `archive.html` template.

## 2026-09-12

Updates for Zola 0.23.5.
Added new config variable: `extra.languages[lang].locale`.
Date format now uses different formats depending on whether `locale` is set or not.
See the README.md file for more details.

## 2026-08-19

Fixed a bug in the archive.html template where years were sorted in random order

## 2026-08-17

Cover images can now be used in the pages.html template in addition to page.html

## 2026-08-16

[Switch to Zola v0.23](https://salif.github.io/linkita/update-2/)
from v0.22.1 and older versions
