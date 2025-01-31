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
| **point of interet's name** | AlphaNum | ✅
| point of interet's description | AlphaNum | ❌

#### Entity: Events
| Attribute | Type |  Mandatory? | Exemple | Comment/Rule |
| --- | --- | --- | --- | --- | 
| **event's name** | AlphaNum | ✅
| event's description | AlphaNum | ❌

### Conceptual Data Model
<img width="1469" alt="Screenshot 2025-01-15 at 15 32 40" src="https://github.com/user-attachments/assets/2bed1d79-1459-4b13-ab3e-9b4cd0c76cec" />

### Logical Data Model
<img width="1504" alt="Screenshot 2025-01-15 at 16 31 58" src="https://github.com/user-attachments/assets/a66dd0cb-0b94-40aa-a460-7fe3e1e0e23a" />

### Physical Data Model
```sql
CREATE TABLE t_users(
   email VARCHAR(255),
   password CHAR(60) NOT NULL, -- bcrypt
   username VARCHAR(50) NOT NULL,
   PRIMARY KEY(email)
);

CREATE TABLE t_maps(
   email VARCHAR(255),
   name VARCHAR(100),
   width SMALLINT CHECK (width > 0),
   height SMALLINT CHECK (width > 0),
   PRIMARY KEY(email, name),
   FOREIGN KEY(email) REFERENCES t_users(email) ON DELETE CASCADE
);

CREATE TABLE t_tiles(
   email VARCHAR(255),
   map_name VARCHAR(100),
   coordinates GEOMETRY, -- PostGIS
   terrain VARCHAR(50),
   description TEXT,
   PRIMARY KEY(email, map_name, coordinates),
   FOREIGN KEY(email, map_name) REFERENCES t_maps(email, name) ON DELETE CASCADE
);

CREATE TABLE t_points_of_interest(
   email VARCHAR(255),
   map_name VARCHAR(100),
   coordinates GEOMETRY,
   name VARCHAR(100),
   description TEXT,
   PRIMARY KEY(email, map_name, coordinates, name),
   FOREIGN KEY(email, map_name, coordinates) REFERENCES t_tiles(email, map_name, coordinates) ON DELETE CASCADE
);

CREATE TABLE t_events(
   email VARCHAR(255),
   map_name VARCHAR(100),
   coordinates GEOMETRY,
   poi_name VARCHAR(100),
   name VARCHAR(100),
   description TEXT,
   PRIMARY KEY(email, map_name, coordinates, poi_name, name),
   FOREIGN KEY(email, map_name, coordinates, poi_name) REFERENCES t_points_of_interest(email, map_name, coordinates, name) ON DELETE CASCADE
);
```

## Database Implementation

### DDL

### DML