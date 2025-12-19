## Documentation of the Process

For this study, I first used ChatGPT to learn about using Wikidata queries and APIs. This was the prompt that I used.

Later, because I am a fan of archaeology, I wanted to find the currently documented archaeological sites located in Turkey. For this, I asked ChatGPT to create a SPARQL query (query languange used by WikiData).

```sparql
SELECT ?site ?siteLabel
WHERE {
  ?site wdt:P31 wd:Q839954;        # instance of archaeological site
        wdt:P17 wd:Q43.            # located in Turkey
  OPTIONAL { ?site wdt:P131 ?location. }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "tr". }
}
LIMIT 10000
```

By using these categories and properties of SPARQL query we can fetch spesific locations, or places. 

- wdt:P31 = instance of
- wd:Q839954 = archaeological site
- wdt:P17 = country
- wd:Q43 = Turkey

I used the [query page](https://query.wikidata.org/) of Wikidata to run this SPARQL query. It also include a documentation with example usages.

It returned a list with 1,177 documented archaeological sites. Here is a small part of the list:

| site                                                   | siteLabel    | location                                               |
| ------------------------------------------------------ | ------------ | ------------------------------------------------------ |
| [wd:Q1293474](http://www.wikidata.org/entity/Q1293474) | Pepuza       | [wd:Q483078](http://www.wikidata.org/entity/Q483078)   |
| [wd:Q1297810](http://www.wikidata.org/entity/Q1297810) | Karşı Kilise | [wd:Q206879](http://www.wikidata.org/entity/Q206879)   |
| [wd:Q1297810](http://www.wikidata.org/entity/Q1297810) | Karşı Kilise | [wd:Q1003182](http://www.wikidata.org/entity/Q1003182) |
| [wd:Q1302343](http://www.wikidata.org/entity/Q1302343) | Trapezopolis | [wd:Q82096](http://www.wikidata.org/entity/Q82096)     |
| [wd:Q1310950](http://www.wikidata.org/entity/Q1310950) | Panionion    | [wd:Q344490](http://www.wikidata.org/entity/Q344490)   |

Later I realized that there were duplicates in the list, since some sites are connected to multiple locations.
To remove duplicates, I used the DISTINCT feature in SPARQL which again I learned via a promp to ChatGPT.

```sql
SELECT DISTINCT ?site ?siteLabel
WHERE {
  ?site wdt:P31 wd:Q839954;   # instance of archaeological site
        wdt:P17 wd:Q43.       # located in Turkey
  SERVICE wikibase:label { bd:serviceParam wikibase:language "tr". }
}
LIMIT 10000
```
This returned a list of **882 distinct** archaeological sites.

## Next steps

The next step would be to compare this number with other countries (such as Greece) in order to see how far ahead or behind we are.

Another important question is whether Turkey is actually behind in archaeological research, or if the lower numbers are simply due to less documentation in Wikidata, rather than fewer excavations.

Also, as another step, querying with locations to create a map would be a good idea. A map for ancient history fanatics that shows old places, ancient cities etc.

## Signature

<img width="400" height="200" alt="download" src="https://github.com/user-attachments/assets/6f751a0f-12d7-4ddf-9f06-e89363a439be" />



