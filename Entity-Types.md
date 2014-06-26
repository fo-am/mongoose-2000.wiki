## some useful sql

Viewing all entities: `select * from sync_entity`

Viewing list of all types of entities present: `select distinct entity_type from sync_entity`

List of attributes are associated with a particular type of entity: `select * from sync_attribute where entity_type='mongoose'`

## common attributes:

It's probably overkill, but everything records who, when and where it was created, plus a deleted value (1=deleted).

```
user|varchar
time|varchar
lat|real
lon|real
deleted|int
```

## the "sync" table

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

```

group-alarm
```
```

group-interaction
```
```

### Group Composition Entities

group-composition
weight
pup-assoc
mate-guard

note



