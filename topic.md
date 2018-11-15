## halfbakery
```yaml
'_:extends': IN:wefindx/idea#halfbakery
'_:emitter': PyPI:metadrive.halfbakery.generate
'_:actions':
  update: <idea_url, title, summary, text>
  delete: <idea_url>
  vote: <idea_url, value>
  addnote: <idea_url, text>
  updnote: <anno_url, text>
  delnote: <anno_url>
author:
  '*': '_:author'
  date: {'*': '_:creation-date#isodate'}
  userlink: {'*': '_:userlink#url'}
  username: {'*': '_:username#string'}
  last_modified: {'*': '_:last-updated#isodate'}
meal: {'*': '::mindey/halfbakery-meal#decimal'}
```