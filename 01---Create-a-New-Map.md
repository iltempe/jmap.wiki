To create a new map with JMAP proceed with following steps:

* Add a dataset in `_data` folder. This dataset must be compliance with [Jekyll directives](https://jekyllrb.com/docs/datafiles/) in terms of formats and must contains data about georeference. Geografical Coordinates must be expressed as field in `lat `and `lon`. See some examples in `_data` folder.

* Add a map file in `_maps` folder, this folder contains files in [markdown](https://it.wikipedia.org/wiki/Markdown) format. The frontmatter of this files rapresents descriptors of the map that you want to generate. Meanings of each fiald are detailed in [this page](https://github.com/iltempe/jmap/wiki/02-Map-Data-Format). See some examples in `_data` folder.

* Build your version of Jekyll [on your server](https://jekyllrb.com/docs/usage/) or with [Github Pages](https://jekyllrb.com/docs/github-pages/)...and that's it!!
