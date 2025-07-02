# Welcome to the Smart Gedcom Genealogy Viewer wiki!
## The problems with current Genealogy apps
I tested a lot of free and paid genealogy apps. These apps are interesting, but very offen they lack the following functionalities:
1. The printout of the genealogy tree takes a lot of pages to display consequent genealogies (more than 100 individuals)
2. The partners of descendants are offen drawn as own boxes (husband and wife are not displayed in the same box), which double the size of the printout for the last generation.
3. Details of individuals are not directly displayed from the genealogiy tree, but displayed separately as a list in alphabetical order after the genealogy. Thus, you have to go through the list, then click the name of the individual to get detail informations.
4. The addition of global informations like history of the patronym, heraldic explanation of the family blason, title page, etc. is not possible or complicated to realize.
5. The display and printout of genealogy tree of details is fix (color of the boxes, content of the boxes, etc.) or very limited
6. The genealogy cannot easily run locally and offline on a mobile or a tablet.
7. Paid versions are not cheap and requires mostly monthly fees.
8. Free versions are limited in functionality or in the number of individuals and are made publicly available.
9. The import and export of gedcom data is not possible (ie proprietary gedcom properties).
10. Most genealogy apps do not run locally but require a server (HTTP/HTTPS).

## Expected functionalities
1. Print the genealogy tree with a minimum of pages, ie maximum 6 pages A4 landscape for a tree of 250 individuals and 8 generations from the root family.
2. Details of individuals directly accessibles from genealogy tree
3. Addition of an unlimited number of pages for global informations not located in gedcom data, ie heraldic, hystory of patronym, etc.
4. Run locally on any terminal, ie smartphone, tablet, laptop, desktop
5. Requires only a standard browser like chrome, edge, firefox, etc. and a local directory to store the html/javascript/css and gedcom files
6. Serverless app which runs locally on client (smartphone, tablet, laptop, desktop)
7. Vanilla javascript without any external framework
8. Open source, totally free without any restriction in number of individuals or number of searches or time limitation or registration
9. Pub free, without cookies or spyware or any trafic analysis.

## Limitations
This project is provided on a best-effort basis, with no guarantees of completeness or correctness.
- Most GEDCOM 5.5.1 properties have been implemented, but not all tags are supported or fully parsed.
- You should always make a backup of your original GEDCOM file before using the application, to preserve the original data.
- External file access is restricted in some web browsers due to CORS (Cross-Origin Resource Sharing) limitations. This may prevent loading local .ged or multimedia files directly. Therefore some features require a shell utility (e.g. bash, awk, or sed) to format or post-process data, especially when converting output files.


