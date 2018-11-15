## halfbakery
```yaml
'_:extends': IN:wefindx/idea#halfbakery
'_:emitter': PyPI:metadrive.halfbakery.generate
author:
  '*': '_:author'
  date: {'*': '_:creation-date#isodate'}
  userlink: {'*': '_:userlink#url'}
  username: {'*': '_:username#string'}
  last_modified: {'*': '_:last-updated#isodate'}
votes:
  "*": "_:vote"
  meal: {'*': '::mindey/halfbakery-meal#decimal'}
  negative: {'*': '_:positive-vote-count#integer'}                                                
  positive: {'*': '_:negative-vote-count#integer'}
```