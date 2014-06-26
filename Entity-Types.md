## Some useful SQL

Viewing all entities: `select * from sync_entity`

Viewing list of all types of entities present: `select distinct entity_type from sync_entity`

List of attributes are associated with a particular type of entity: `select * from sync_attribute where entity_type='mongoose'`

## Common attributes:

It's probably overkill, but everything records who, when and where it was created, plus a deleted value (1=deleted), so you'll find these on all the entities below.

```
user|varchar
time|varchar
lat|real
lon|real
deleted|int
```

## varchar types

varchar is used for lots of things

* unique ids - references to other entities
* lists of unique ids - comma separated (e.g. 'pregnant' in the group composition)
* selections from choices (see below)

These are all the type/choices in the database. I don't have a mapping of types to attributes, could be done...?

| type | possible values |
|------|-----------------|
|sizes | small medium large |
|pupcare-type | carry lead sniff play sniff |
|aggression-over| food escort nothing other |
|aggression-level| block snap chase push fight |
|interaction-outcome| retreat advance fight-retreat fight-win |
|alarm-cause| predator other-pack humans other unknown |
|move-direction| to from |
|move-to| latrine water food nothing den unknown |
|strength| none weak medium strong |
|gender| male female unknown |

## Entity Hierarchy

There are connections between some of the entities (so some of them are "owned" by their parents). This is used to group mongoose by packs, and observations by a session entity. The observations could also probably be calculated/verified using the recording times.

| parent | attribute name (in child) | children |
|--------|----------------|----------|
| pack   | pack | mongoose |
| pup-focal | parent | pup-focal-pupaggr pup-focal-nearest pup-focal-pupfind pup-focal-pupcare |
| group-composition | parent | weight pup-assoc mate-guard |

## The "sync" table

Used for everything that has to be synchronised across tablets (mongooses and packs)

pack:
```
name|varchar
user|varchar
time|varchar
lat|real
lon|real
deleted|int
```

mongoose:
```
name|varchar
gender|varchar
pack-id|varchar
litter-code|varchar
chip-code|varchar
dob|varchar
user|varchar
time|varchar
lat|real
lon|real
deleted|int
```

## The "stream" table

Used for things that are one-off observations (pup focals, group compositions etc) - the majority of the data.

### Pup Focal entities

The top level pup focal entity - there are a set of observation entities that link to this.

pup-focal:
```
user|varchar
time|varchar
lat|real
lon|real
pack-width|int
pack-depth|int
pack-count|int
deleted|int
```

pup-focal-nearest
```
id-nearest|varchar
id-list-close|varchar
parent|varchar
user|varchar
time|varchar
lat|real
lon|real
scan-time|varchar
over|varchar
level|varchar
```
pup-focal-pupfeed

```
size|varchar
id-who|varchar
parent|varchar
user|varchar
time|varchar
lat|real
lon|real
```

pup-focal-pupaggr
```
over|varchar
level|varchar
id-with|varchar
initiate|varchar
parent|varchar
user|varchar
time|varchar
lat|real
lon|real
win|varchar
```

pup-focal-pupfind
```
scan-time|varchar
size|varchar
parent|varchar
user|varchar
time|varchar
lat|real
lon|real
```

pup-focal-pupcare
```
type|varchar
id-who|varchar
parent|varchar
user|varchar
time|varchar
lat|real
lon|real
```

### Group event observation entities

group-move
```
destination|varchar
pack-width|int
pack-depth|int
pack-count|int
id-leader|varchar
user|varchar
time|varchar
lat|real
lon|real
```

group-alarm
```
cause|varchar
id-caller|varchar
others-join|varchar
user|varchar
time|varchar
lat|real
lon|real
```

group-interaction
```
outcome|varchar
id-other-pack|varchar
id-leader|varchar
duration|int
user|varchar
time|varchar
lat|real
lon|real
```

### Group composition entities

group-composition
```
user|varchar
time|varchar
lat|real
lon|real
deleted|int
pack|varchar
present|varchar
pregnant|varchar
group-comp-code|varchar 
baby-seen|varchar
baby-byelim|varchar
```

weight
```
user|varchar
time|varchar
lat|real
lon|real
deleted|int
name|varchar
weight|real
accurate|int
parent|varchar
id-mongoose|varchar
```

pup-assoc
```
user|varchar
time|varchar
lat|real
lon|real
deleted|int
name|varchar
id-escort|varchar
accurate|varchar
strength|varchar
parent|varchar
id-mongoose|varchar
```

mate-guard
```
user|varchar
time|varchar
lat|real
lon|real
deleted|int
name|varchar
id-escort|varchar
accurate|varchar
strength|varchar
parent|varchar
id-mongoose|varchar
pester|int
```
## Other

Notes can be added at any time, and just contain some text:

note
```
text|varchar
user|varchar
time|varchar
lat|real
lon|real
```

## More SQL

### Getting the name from a unique id
Say we have this unique id which we don't want to be visible: `sys-0.5236879447305325:0.7373497349602974`, we can look up the name with the following:

```
select n.value from sync_entity as e 
join sync_value_varchar as n 
on n.entity_id = e.entity_id and attribute_id = 'name' 
where e.unique_id = 'sys-0.5236879447305325:0.7373497349602974'
```

Which should pop out: `GM087`
