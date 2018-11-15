## halfbakery
```yaml
'_:extends': IN:wefindx/idea#halfbakery
'_:emitter': PyPI:metadrive.halfbakery.generate
'_:actions:'
  addnote: <text> - Creates an annotation to a Halfbakery idea.
  delete: <idea_url> - Deletes own Halfbakery idea.
  delnote: <anno_url> - Deletes own annotation from Halfbakery.
  update: <idea_url> - Edits own Halfbakery idea.
  updnote: <anno_url, text> - Edits own annotation to a Halfbakery idea.
  vote: '<value: int> - Changes your vote on a Halfbakery idea. Value can be betwee
    -1, 0, 1.'
author:
  '*': '_:author'
  date: {'*': '_:creation-date#isodate'}
  userlink: {'*': '_:userlink#url'}
  username: {'*': '_:username#string'}
  last_modified: {'*': '_:last-updated#isodate'}
meal: {'*': '::mindey/halfbakery-meal#decimal'}
```