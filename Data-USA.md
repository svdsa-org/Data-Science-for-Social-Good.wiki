https://datausa.io/about/api/

https://github.com/DataUSA/datausa-api/wiki

# [Introduction](#introduction)

what is data usa

what are the different sources and their credibility

# [Navigating API](#navigating-api)
| County                      |        Geocode |
| --------------------------- | -------------- |
| Santa Clara                 |   05000US06085 |

| City                        |        Geocode |
| --------------------------- | -------------- |
| San Jose, CA                | 16000US0668000 |
| Alum Rock, CA               | 16000US0601458 |
| Burbank, Santa Clara County | 16000US0608968 |
| Cambrian Park               | 16000US0610088 |
| Campbell, CA                | 16000US0610345 |
| Cupertino, CA               | 16000US0617610 |
| East Foothills              | 16000US0620598 |
| Fremont, CA                 | 16000US0626000 |
| Fruitdale                   | 16000US0627080 |
| Los Gatos, CA               | 16000US0644112 |
| Milpitas, CA                | 16000US0647766 |
| Morgan Hill, CA             | 16000US0649278 |
| Santa Clara, CA             | 16000US0669084 |
| Saratoga, CA                | 16000US0670280 |
| Sunnyvale, CA               | 16000US0677000 |

# [Using the API](#using-api)

The DataUSA API uses URL based calls to DataUSA's servers, returning JSON structured data. The most basic style of URL call to the [Data API](https://github.com/DataUSA/datausa-api/wiki/Data-API) is

`http://api.datausa.io/api/?show=cip&sumlevel=all`

The `show` parameter is required, and should be one of the attributes listed in DataUSA's [Attribute API](https://github.com/DataUSA/datausa-api/wiki/Attribute-API). The `sumlevel` parameter allows changes in granularity.

To filter this to just geographical areas we are interested in, we can add the `geo` tag, using one of the geocodes in the [API Navigation](#navigating-api) section.

`http://api.datausa.io/api/?show=cip&sumlevel=all&geo=05000US06085`

This would show us CIP (Classification of Instructional Programs) data for all of Santa Clara County.

We can also add the `required` parameter, which lets us pull specific columns from the data tables DataUSA references. The full structure of these data tables can be found at [https://api.datausa.io/api/variables/](https://api.datausa.io/api/variables/).

To determine which columns you can search for, you should look for any attributes used as a `show` parameter. The columns of tables containing any of these parameters will be searchable. Additionally, not including the `request` parameter, as in the above URL, allows us to see all the columns for tables with this parameter.

We can also make calls to specific regions (useful for exploring the county/city level data structures) with

`http://api.datausa.io/attrs/geo/05000US06085/children/`

and

`http://api.datausa.io/attrs/geo/05000US06085/parents/`

which return children and parents, respectively, of the region given by the geocode.