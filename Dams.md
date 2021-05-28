This is a work in progress to represent a Dam that includes links to time series data. The use case is based around representing resources about a dam in the USBR RISE system or USACE NID system, that presumably is schema:about a dam in /ref/dams as hosted by UFOKN.

This example is defined around this resource https://data.usbr.gov/catalog/4367


```
{
 "@context": [
  "https://opengeospatial.github.io/ELFIE/json-ld/elf.jsonld",
  "https://opengeospatial.github.io/ELFIE/json-ld/hyf.jsonld",
  "https://opengeospatial.github.io/ELFIE/json-ld/sosa.jsonld"
 ],
 "@id": "https://geoconnex.us/usbr/rise/locations/01049265",
 "@type": [
  "http://www.opengeospatial.org/standards/waterml2/hy_features/HY_HydroLocation",
  "http://www.opengeospatial.org/standards/waterml2/hy_features/HY_HydrometricFeature",
  "sosa:Sample"
 ],
 "name": "Nambe Falls Reservoir and Dam",
 "about": "https://geoconnex.us/ref/dams/NM00412", #based on USACE NID NM00412
 "HY_HydroLocationType": "dam",
 "realizedNexus": [ #IDK about this
  {
   "@id": "https://opengeospatial.github.io/ELFIE/usgs/huc12pp/uswb/010300032404",
   "@type": "http://www.opengeospatial.org/standards/waterml2/hy_features/HY_HydroNexus"
  }
 ],
 "isSampleOf": [ # dont htink we need this
  {
   "@id": "https://opengeospatial.github.io/ELFIE/usgs/nhdplusflowline/uswb/010300032404",
   "@type": "http://www.opengeospatial.org/standards/waterml2/hy_features/HY_HydrographicNetwork"
  }
 ],
 "isFeatureOfInterestOf": [
  {
   "@id": "https://data.usbr.gov/catalog/4367/item/6112",
   "@type": "ssn-ext:ObservationCollection"
  },
  {
   "@id": "https://data.usbr.gov/catalog/4367/item/6113",
   "@type": "ssn-ext:ObservationCollection"
  },
  {
   "@id": "https://data.usbr.gov/catalog/4367/item/6114",
   "@type": "ssn-ext:ObservationCollection"
  },
  {
   "@id": "https://data.usbr.gov/catalog/4367/item/6115",
   "@type": "ssn-ext:ObservationCollection"
  },
  {
   "@id": "https://data.usbr.gov/catalog/4367/item/6116",
   "@type": "ssn-ext:ObservationCollection"
  }
 ],
 "geo": {
  "@type": "schema:GeoCoordinates",
  "schema:latitude": 35.97499,
  "schema:longitude": -105.91753
 },
 "gsp:hasGeometry": {
   "@type": "sf:Point",
   "gsp:asWKT": {
        "@type": "gsp:wktLiteral",
        "@value": "POINT (-105.91753 435.97499)"
   }
}
```