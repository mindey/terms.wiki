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
  'recipient': {'*': 'WD:Q1339255'},
  'text': {'*': '_:body-text'},
  '*': '_:message'}
```

## source2
```yaml
{'time': {'*': '_:creation-date#unixtime'},
  'results': [{'from': {'*': 'WD:Q974688'},
    'to': {'*': 'WD:Q1339255'},
    'message': {'*': '_:body-text'},
    '*': '_:message'}],
  '*': ''}
```