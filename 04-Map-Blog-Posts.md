Jmap allow also to map posts of your blog. In Jekyll you have to put all posts in the `_post` folder in files named for example like this 2017-08-21-post-title.md

Every post of Jekyll can have a yaml front matter. To write a post in Jekyll you can read [this instructions](https://jekyllrb.com/docs/posts/).

If you want to map you post you have to put in the front matter for example like this:

    ---
    layout: post
    title:  "Seattle!"
    date:   2014-09-14 10:18:56
    categories: jekyll
    map: "Tuscany Museums"
    lat: 47.6097
    lon: -122.3331
    description: "Seattle is a coastal seaport city and the seat of King County, in the U.S. state of Washington. 
    With an estimated 652,405 residents as of 2013, Seattle is the largest city in the Pacific Northwest region of 
    North America and the fastest-growing major city in the United States. Source: Wikipedia"
    ---

To view the post on a map the important fields are:
- title: the title of the post that will be insert in marker popup on the map
- map: the title of the map where you want to see the post
- lat: latitude location coordinate
- lon: longitude location coordinate
