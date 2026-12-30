# Changelog

All notable changes to this project will be documented in this file.

## [1.2.0] - 2023-08-08

### Added
- Money::quantum($scale|null) returns the smallest significant number for calculation
for example quantum(2) returns a Money object with value '0.01'.

### Changed
- comp() now assumes comparison against zero if no argument provided.
- __get() explicitly returns mixed type (thanks @JaberWiki).
- Improved machine-readability of change log.


## [1.1.0]

Added:
- Money::quantum($scale|null) returns the smallest significant number for calculation
for example quantum(2) returns a Money object with value '0.01'.

Changed:
- comp() now assumes comparison against zero if no argument provided.
- __get() explicitly returns mixed type (thanks @JaberWiki).


## [1.0.1]

Bugs:

- Fixed error in rounding at scale 0.

## [1.0.0]

- First production release
