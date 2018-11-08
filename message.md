```yaml
aliases:
  en: ['message']
definitions:
  en: Certain influence.
```
## source1
```yaml
{'date': {'*': '_:creation-date#isodate'},
  'sender': {'*': 'WD:Q974688'},
  'text': {'*': '_:body-text'},
  '*': '_:message'}
```

## source1b
```yaml
'_:extends': _:message#version-1
date: {'*': '_:creation-date#isodate'}
recipient: {'*': 'WD:Q1339255'}
```

## source2
```yaml
{'time': {'*': '_:creation-date#unixtime'},
  'results': [{'from': {'*': 'WD:Q974688'},
    'message': {'*': '_:body-text'},
    '*': '_:message'}],
  '*': ''}
```