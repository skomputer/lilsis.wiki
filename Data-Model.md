# Data model

For the most part, data in LittleSis can be divided into two types: user and wiki. User data is information associated with users, groups, and other website-related data. These tables not "public" in the same way the wiki data is. 

The data is stored in a relational database and all models have 'id' as their primary key. 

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
## Entity Types

Types are how LittleSis implements the [Class Table Inheritance pattern](https://www.martinfowler.com/eaaCatalog/classTableInheritance.html), a technique for reconciling object inheritance with database table non-inheritance in ORMs. Class Table Inheritance stores the *extra* fields of subclasses in their own tables in the database.

Besides having a primary type of either "Org" or "Person", entities can have a number of optional secondary types. These types are stored in table called 'extension definition': 

```

+----+-----------------------------+---------------------------------+------------+-----------+------+
| id | name                        | display_name                    | has_fields | parent_id | tier |
+----+-----------------------------+---------------------------------+------------+-----------+------+
|  1 | Person                      | Person                          |          1 |      NULL |    1 |
|  2 | Org                         | Organization                    |          1 |      NULL |    1 |
|  3 | PoliticalCandidate          | Political Candidate             |          1 |         1 |    2 |
|  4 | ElectedRepresentative       | Elected Representative          |          1 |         1 |    2 |
|  5 | Business                    | Business                        |          1 |         2 |    2 |
|  6 | GovernmentBody              | Government Body                 |          1 |         2 |    2 |
|  7 | School                      | School                          |          1 |         2 |    2 |
|  8 | MembershipOrg               | Membership Organization         |          0 |         2 |    2 |
|  9 | Philanthropy                | Philanthropy                    |          0 |         2 |    2 |
| 10 | NonProfit                   | Other Not-for-Profit            |          0 |         2 |    2 |
| 11 | PoliticalFundraising        | Political Fundraising Committee |          1 |         2 |    2 |
| 12 | PrivateCompany              | Private Company                 |          0 |         2 |    3 |
| 13 | PublicCompany               | Public Company                  |          1 |         2 |    3 |
| 14 | IndustryTrade               | Industry/Trade Association      |          0 |         2 |    3 |
| 15 | LawFirm                     | Law Firm                        |          0 |         2 |    3 |
| 16 | LobbyingFirm                | Lobbying Firm                   |          0 |         2 |    3 |
| 17 | PublicRelationsFirm         | Public Relations Firm           |          0 |         2 |    3 |
| 18 | IndividualCampaignCommittee | Individual Campaign Committee   |          0 |         2 |    3 |
| 19 | Pac                         | PAC                             |          0 |         2 |    3 |
| 20 | OtherCampaignCommittee      | Other Campaign Committee        |          0 |         2 |    3 |
| 21 | MediaOrg                    | Media Organization              |          0 |         2 |    3 |
| 22 | ThinkTank                   | Policy/Think Tank               |          0 |         2 |    3 |
| 23 | Cultural                    | Cultural/Arts                   |          0 |         2 |    3 |
| 24 | SocialClub                  | Social Club                     |          0 |         2 |    3 |
| 25 | ProfessionalAssociation     | Professional Association        |          0 |         2 |    3 |
| 26 | PoliticalParty              | Political Party                 |          0 |         2 |    3 |
| 27 | LaborUnion                  | Labor Union                     |          0 |         2 |    3 |
| 28 | Gse                         | Government-Sponsored Enterprise |          0 |         2 |    3 |
| 29 | BusinessPerson              | Business Person                 |          1 |         1 |    2 |
| 30 | Lobbyist                    | Lobbyist                        |          1 |         1 |    2 |
| 31 | Academic                    | Academic                        |          0 |         1 |    2 |
| 32 | MediaPersonality            | Media Personality               |          0 |         1 |    3 |
| 33 | ConsultingFirm              | Consulting Firm                 |          0 |         2 |    3 |
| 34 | PublicIntellectual          | Public Intellectual             |          0 |         1 |    3 |
| 35 | PublicOfficial              | Public Official                 |          0 |         1 |    2 |
| 36 | Lawyer                      | Lawyer                          |          0 |         1 |    2 |
| 37 | Couple                      | Couple                          |          1 |      NULL |    1 |
+----+-----------------------------+---------------------------------+------------+-----------+-
```
The column 'has_fields' indicates if there is a table and model with additional information for that particular type. Some types such as Business Person and School have their own table with special fields for those types. Others like labor unions and political parity do not. 

## Relationship

A relationship represents a connection between two entities. There are 12 types of relationships in LittleSis. For some relationship type this is a directionality directionality and the following conventions apply: 

* Entity1 has a position within Entity2
* Entity1 attended school at Entity2
* Entity1 is a member of Entity2
* Entity1 made a donation to Entity2
* Entity1 lobbied Entity2
* Entity1 is an owner of Entity2

