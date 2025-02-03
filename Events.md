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
```sql
DROP TABLE IF EXISTS t_events, t_points_of_interest, t_tiles, t_maps, t_users;

CREATE TABLE t_users(
	id INT GENERATED ALWAYS AS IDENTITY,
    email VARCHAR(255) NOT NULL,
    password CHAR(60) NOT NULL, -- bcrypt
    username VARCHAR(50) NOT NULL,
    CONSTRAINT t_users_pkey PRIMARY KEY(id),
    CONSTRAINT t_users_ukey UNIQUE (email)
);

CREATE TABLE t_maps(
	id INT GENERATED ALWAYS AS IDENTITY,
    user_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    width SMALLINT CHECK (width > 0),
    height SMALLINT CHECK (height > 0),
    CONSTRAINT t_maps_pkey PRIMARY KEY (id),
    CONSTRAINT t_maps_ukey UNIQUE (user_id, name),
    CONSTRAINT t_users_maps_fkey FOREIGN KEY(user_id) REFERENCES t_users(id) ON DELETE CASCADE
);

CREATE TABLE t_tiles(
	id INT GENERATED ALWAYS AS IDENTITY,
    map_id INT NOT NULL,
    coordinates GEOMETRY NOT NULL, -- PostGIS
    terrain VARCHAR(50),
    description TEXT,
    CONSTRAINT t_maps_tiles_pkey PRIMARY KEY(id),
    CONSTRAINT t_maps_tiles_ukey UNIQUE(map_id, coordinates),
    CONSTRAINT t_maps_tiles_fkey FOREIGN KEY(map_id) REFERENCES t_maps(id) ON DELETE CASCADE
);

CREATE TABLE t_points_of_interest(
	id INT GENERATED ALWAYS AS IDENTITY,
	tile_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    CONSTRAINT t_tiles_points_of_interest_pkey PRIMARY KEY(id),
    CONSTRAINT t_tiles_points_of_interest_ukey UNIQUE(tile_id, name),
    CONSTRAINT t_tiles_points_of_interest_fkey FOREIGN KEY(tile_id) REFERENCES t_tiles(id) ON DELETE CASCADE
);

CREATE TABLE t_events(
	id INT GENERATED ALWAYS AS IDENTITY,
	poi_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    CONSTRAINT t_points_of_interest_events_pkey PRIMARY KEY(id),
    CONSTRAINT t_points_of_interest_events_ukey UNIQUE(poi_id, name),
    CONSTRAINT t_points_of_interest_events_fkey FOREIGN KEY(poi_id) REFERENCES t_points_of_interest(id) ON DELETE CASCADE
);
```

### DML
```sql
-- Insert users
INSERT INTO t_users (email, password, username) VALUES
('user1@example.com', 'hashedpassword1', 'UserOne'),
('user2@example.com', 'hashedpassword2', 'UserTwo');

-- Store user IDs for reference
WITH users AS (
    SELECT id FROM t_users ORDER BY id
)
-- Insert maps
INSERT INTO t_maps (user_id, name, width, height) VALUES
((SELECT id FROM users OFFSET 0 LIMIT 1), 'Map One', 4, 3),
((SELECT id FROM users OFFSET 0 LIMIT 1), 'Map Two', 5, 4),
((SELECT id FROM users OFFSET 1 LIMIT 1), 'Map Three', 3, 3);

-- Store map IDs for reference
WITH maps AS (
    SELECT id FROM t_maps ORDER BY id
)
-- Insert tiles
INSERT INTO t_tiles (map_id, coordinates, terrain, description) VALUES
((SELECT id FROM maps OFFSET 0 LIMIT 1), ST_SetSRID(ST_MakePoint(0, 0), 4326), 'Grass', 'Starting point'),
((SELECT id FROM maps OFFSET 0 LIMIT 1), ST_SetSRID(ST_MakePoint(1, 1), 4326), 'Forest', 'Dense trees'),
((SELECT id FROM maps OFFSET 0 LIMIT 1), ST_SetSRID(ST_MakePoint(3, 2), 4326), 'Mountain', 'Rocky terrain'),
((SELECT id FROM maps OFFSET 1 LIMIT 1), ST_SetSRID(ST_MakePoint(2, 3), 4326), 'Desert', 'Hot and dry'),
((SELECT id FROM maps OFFSET 2 LIMIT 1), ST_SetSRID(ST_MakePoint(1, 2), 4326), 'Swamp', 'Muddy and wet');

-- Store tile IDs for reference
WITH tiles AS (
    SELECT id FROM t_tiles ORDER BY id
)
-- Insert points of interest
INSERT INTO t_points_of_interest (tile_id, name, description) VALUES
((SELECT id FROM tiles OFFSET 0 LIMIT 1), 'Village', 'A small farming village'),
((SELECT id FROM tiles OFFSET 1 LIMIT 1), 'Ancient Ruins', 'Remnants of a lost civilization'),
((SELECT id FROM tiles OFFSET 2 LIMIT 1), 'Cave Entrance', 'A dark and foreboding cave'),
((SELECT id FROM tiles OFFSET 3 LIMIT 1), 'Oasis', 'A lush refuge in the desert');

-- Store POI IDs for reference
WITH pois AS (
    SELECT id FROM t_points_of_interest ORDER BY id
)
-- Insert events
INSERT INTO t_events (poi_id, name, description) VALUES
((SELECT id FROM pois OFFSET 0 LIMIT 1), 'Festival', 'A yearly celebration in the village'),
((SELECT id FROM pois OFFSET 1 LIMIT 1), 'Ghost Sighting', 'A mysterious ghost appears at night'),
((SELECT id FROM pois OFFSET 2 LIMIT 1), 'Bandit Ambush', 'Bandits lurk near the cave entrance');
```