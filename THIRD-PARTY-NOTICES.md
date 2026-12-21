# Third-party notices

The `LICENSE` file covers FAO's code. This repository also contains files written by others, listed here, which keep their own
licences. The licence shown is the one stated in the file itself, unless noted. This list was made from the file headers on
2026-12-21. It is information, not legal advice. Libraries that Maven downloads during the build are not listed.

| Files | Component | Copyright | Licence |
|---|---|---|---|
| `scripts/winos/bin/7z` | 7-Zip 9.20 | 1999-2010 Igor Pavlov | Not stated in the file; the project publishes it under the **LGPL 2.1 or later**, with a restriction on the unRAR code |
| `scripts/winos/bin/graphvis` | Graphviz 2.36 (part) with the libraries it needs | See "Programs for Windows" below | See "Programs for Windows" below |
| `scripts/winos/bin/psql` | PostgreSQL 9.2.6 client programs with the libraries they need | 1996-2012 PostgreSQL Global Development Group; 1994 Regents of the University of California | PostgreSQL licence (not stated in the files). For the libraries see "Programs for Windows" below |
| `scripts/common/schemaSpy_5.0.0.jar` | SchemaSpy 5.0.0 | John Currier (not checked in the file) | Not stated in the file; the project publishes it under the **LGPL 2.1** |
| `scripts/common/postgresql-9.1-901.jdbc4.jar` | PostgreSQL JDBC driver 9.1-901 | PostgreSQL Global Development Group (not checked in the file) | Not stated in the file; the project publishes it under the BSD licence |
| `doc` | Database documentation pages made by SchemaSpy. Each folder has its `schemaSpy.js` and a copy of jQuery | jQuery: 2010 John Resig; 2010 The Dojo Foundation | jQuery: MIT or GPL 2. SchemaSpy script: as SchemaSpy |
| `data/waiheke.7z` | Waiheke Island sample data | The data names Land Information New Zealand (Landonline) as its source | **Not stated in the file** |

## Programs for Windows
`scripts/winos/bin` holds ready-built programs, without their licence texts. The licences below are the ones the projects publish;
apart from the FSF libraries, the files themselves mostly don't state them. **Check them before distributing these files**, as several
require the licence text, and the LGPL ones the source code or an offer of it.

| Folder | Component | Licence published by the project |
|---|---|---|
| `graphvis/bin` | Graphviz 2.36 | EPL 1.0 |
| `graphvis/bin` | GLib 2.24, Pango 1.28, librsvg, libintl, libiconv, libltdl | LGPL |
| `graphvis/bin` | cairo | LGPL 2.1 or MPL 1.1 |
| `graphvis/bin` | FreeType | FreeType licence or GPL 2 |
| `graphvis/bin` | Expat, Fontconfig, libpng, libxml2, zlib | MIT, or a similar permissive licence |
| `psql` | OpenSSL 1.0.1f | OpenSSL and SSLeay licences |
| `psql` | libiconv 1.14, libintl 0.18.1 | LGPL |
| `psql` | libxml2, libxslt, zlib 1.2.8 | MIT, or a similar permissive licence |
