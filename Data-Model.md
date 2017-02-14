# Data model

For the most part, data in LittleSis can be divided into two types: user and wiki. User data is information associated with users, groups, and other website-related data. These tables not "public" in the same way the wiki data is. 

The data is stored in a relatioable database and all models have 'id' as their primary key. 

## [Entity](https://github.com/skomputer/lilsis/blob/master/app/models/entity.rb)

This is the "main" model in LittleSis that stores essential information about a person or organization. At it's core, LittleSis is a database of entities. 

There are two types of entities, _People_ and _Organizations_ identity by 'Org' or 'Person' in the field _primary_ext_.

Entity Fields:

```
name - name of person or entity
blurb - short explanatory sentence (limit 200 char)
summary - longer text write-up, often similar to a biography
notes - msc. notes about the entity
website - URL of entity's website
parent_id - id of parent entity, if the entity is a sub-organization of another entity. 
primary_ext - 'Org' or 'Person'
start_date - Date of entity creation (or birthdate for person)
end_date - Date when entity ceased to exist (or date of death for person)
is_current - indicates whether the Entity still exists; this field is used to disambiguate whether an entity does or doesn't exist when it's end_date is blank
is_deleted - indicates if the entity has been deleted
merged_id - id of there entity, if this entity has been merged into another 
link_count - how many 'relationships' this entity has
delta - used by sphinx 
created_at - date/time entity was created
updated_at - date/time entity was last updated
last_user_id - id of the user (SfGuardUser) who last updated the entity

```
