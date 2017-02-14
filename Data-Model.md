# Data model

For the most part, data in LittleSis can be divided into two types: user and wiki. User data is information associated with users, groups, and other website-related data. These tables not "public" in the same way the wiki data is. 

## [Entity](https://github.com/skomputer/lilsis/blob/master/app/models/entity.rb)

This is the "main" model in LittleSis that stores essential information about a person or organization. At it's core, LittleSis is a database of entities. 

There are two types of entities, _People_ and _Organizations_ identity by 'Org' or 'Person' in the field _primary_ext_.
