**Vrac à Nantes** is an open-source project that aims to ease people to buy products without packaging and therefore reduce the amount of generated wastes.

The result of this project is visible on [http://vracanantes.fr](http://vracanantes.fr)

# Data source
Almost no data is hosted by this project. The shops are registered on the Open Data map [OpenStreetMap](http://openstreetmap.org) and identified with the tag `bulk_purchase`. This tag describes if the shop is selling product without packaging. See [https://wiki.openstreetmap.org/wiki/Key:bulk_purchase](https://wiki.openstreetmap.org/wiki/Key:bulk_purchase) for details.

To get data from [OpenStreetMap](http://openstreetmap.org) , we use the [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) to search shop in a particular area applying some filters. You can see an example in our repository with the [getContent.html](https://github.com/vivreanantes/vracanantes/blob/master/getContent.html) that performs an [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) to get shops that have the value `yes` or `only` for the `bulk_purchase` tag. Some additional shops are also identified by their [OpenStreetMap](http://openstreetmap.org) identifier to complete the list and a blacklist is also possible to remove some shops that we don't want to be displayed on the map.

