# Events

## Database conception and modelisation

### Data dictionnary

#### Entity: Users
| Attribute | Type | Mandatory? | Exemple | Comment/Rule |
| --- | --- | --- | --- | --- |
| **email** | AlphaNum | ✅ | 1337@fakemail.com |
| password | AlphaNum | ✅ | qwerty7* |
| username | AlphaNum | ✅ | H4X0R |

#### Entity: Maps
| Attribute | Type | Mandatory? | Exemple | Comment/Rule |
| --- | --- | --- | --- | --- |
| **map's name** | AlphaNum | ✅ | True Map, Draft Map 1 |
| width | Num | ✅ | 10 |
| height | Num | ✅ | 10 |

#### Entity: Tiles
| Attribute | Type | Mandatory? | Exemple | Comment/Rule |
| --- | --- | --- | --- | --- |
| **coordinates** | GEOMETRY | ✅ | (0,0) |
| terrain | Alpha | ✅ | Desert, Forest, Ocean, Uncharted |
| tile description | AlphaNum | ❌ | A vast expanse of shimmering red sands, where the winds howl with secrets of the past |

#### Entity: Points of Interest
| Attribute | Type | Mandatory? | Exemple | Comment/Rule |
| --- | --- | --- | --- | --- |
| **point of interet's name** | AlphaNum | ✅ | Pyramid's head |
| point of interet's description | AlphaNum | ❌ | The winds of the last great storm have revealved the top part of an ancient buried pyramid |

#### Entity: Events
| Attribute | Type |  Mandatory? | Exemple | Comment/Rule |
| --- | --- | --- | --- | --- | 
| **event's name** | AlphaNum | ✅ | Undead activity |
| event's description | AlphaNum | ❌ | Adventurers on business in the area have reported sightings of undead romaing around the pyramid, they seem drawn to it ... |

### Conceptual Data Model
<img width="1469" alt="Screenshot 2025-01-15 at 15 32 40" src="https://github.com/user-attachments/assets/2bed1d79-1459-4b13-ab3e-9b4cd0c76cec" />

### Logical Data Model
<img width="1504" alt="Screenshot 2025-01-15 at 16 31 58" src="https://github.com/user-attachments/assets/a66dd0cb-0b94-40aa-a460-7fe3e1e0e23a" />

### Physical Data Model
```sql
CREATE TABLE t_users(
   email VARCHAR(50),
   password VARCHAR(50),
   username VARCHAR(50),
   PRIMARY KEY(email)
);

CREATE TABLE t_maps(
   email VARCHAR(50),
   name VARCHAR(50),
   width SMALLINT,
   height SMALLINT,
   PRIMARY KEY(email, name),
   FOREIGN KEY(email) REFERENCES t_users(email)
);

CREATE TABLE t_tiles(
   email_map_name VARCHAR(50),
   map_name VARCHAR(50),
   coordinates TEXT,
   terrain VARCHAR(50),
   description VARCHAR(500),
   PRIMARY KEY(email_map_name, map_name, coordinates),
   FOREIGN KEY(email_map_name, map_name) REFERENCES t_maps(email, name)
);

CREATE TABLE t_points_of_interest(
   email_map_name VARCHAR(50),
   map_name VARCHAR(50),
   coordinates TEXT,
   name VARCHAR(100),
   description VARCHAR(5000),
   PRIMARY KEY(email_map_name, map_name, coordinates, name),
   FOREIGN KEY(email_map_name, map_name, coordinates) REFERENCES t_tiles(email_map_name, map_name, coordinates)
);

CREATE TABLE t_events(
   email_map_name_poi_name VARCHAR(50),
   map_name_poi_name VARCHAR(50),
   coordinates_poi_name TEXT,
   poi_name VARCHAR(100),
   name VARCHAR(100),
   description VARCHAR(5000),
   PRIMARY KEY(email_map_name_poi_name, map_name_poi_name, coordinates_poi_name, poi_name, name),
   FOREIGN KEY(email_map_name_poi_name, map_name_poi_name, coordinates_poi_name, poi_name) REFERENCES t_points_of_interest(email_map_name, map_name, coordinates, name)
);
```

## Database Implementation

### DDL

### DML