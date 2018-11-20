```yaml
aliases:
  en: ['country']
  lt: ['šalis']
  cn: ['国家']
  ja: ['国']
  de: ['Land']
  ru: ['страна']
descriptions:
  en: A country is a region that is identified as a distinct national entity in political geography.
```

# test-source
```yaml
'@name': {'*': '_:name'}
gdppc: {'*': '_:gdp-per-capita#yearly-gdp-usd-float64'}
neighbor:
- '*': '_:neighboring-country'
  '@direction': {'*': '_:geo-direction'}
  '@name': {'*': '_:name'}
rank: {'*': '_:rank#integer'}
year: {'*': '_:date#isoformat'}
```