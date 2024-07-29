# Campaigns
Campaigns are the first element to be considered in the app. There can be no WestMarches game happening if there's no campaign within which the game can take place.

## Database conception and modelisation

### Data dictionnary

#### Entity: Campagin

| Attribute | Type | Length/Accuracy | Mandatory | Exemple |
| --- | --- | --- | --- | --- |
| **Name** | Text | 200 | ✅ | Par delà les sommets hercyniens |
| Description | Text | 2000 | ❌ | Un passage a été ouvert dans les montagnes hercyniennes, braverez vous les élements pour détérer les trésors enfouies? |
| Image | Text | 42 | ❌ | Lorem-ipsum-dolor-sit-amet.png |
| Public | Boolean | | ✅ | Yes |

### Conceptual Data Model
<img width="406" alt="Screenshot 2024-07-27 at 12 09 51" src="https://github.com/user-attachments/assets/461a503a-ef82-47e4-a6f8-a249c5165e83">


### Logical Data Model
<img width="486" alt="Screenshot 2024-07-27 at 12 12 32" src="https://github.com/user-attachments/assets/664bc5bd-9548-4632-a7ee-d419e4d86eac">


### Physical Data Model
```sql
CREATE TABLE t_campaigns(
   campaign_name VARCHAR(200),
   campaign_desc VARCHAR(2000),
   campaign_img VARCHAR(42),
   campaign_is_public LOGICAL,
   PRIMARY KEY(campaign_name)
);
```

## Database Implementation

### DDL
```sql
DROP TABLE IF EXISTS t_campaigns;

CREATE TABLE t_campaigns(
	id_campaign INT GENERATED ALWAYS AS IDENTITY,
  	campaign_name VARCHAR(200),
   	campaign_desc VARCHAR(2000),
   	campaign_img VARCHAR(42),
   	campaign_is_public boolean NOT NULL,
   	CONSTRAINT t_campaigns_ukey UNIQUE (campaign_name),
   	CONSTRAINT t_campaigns_pkey PRIMARY KEY(id_campaign)
);
```

### DML
```sql
DELETE FROM t_campaigns;

INSERT INTO t_campaigns (campaign_name, campaign_desc, campaign_is_public, campaign_img) VALUES 
	('Par delà les sommets hercyniens', 'Un passage a été ouvert dans les montagnes hercyniennes, braverez vous les élements pour détérer les trésors enfouies?', TRUE, 'Lorem-ipsum-dolor-sit-amet.png'),
	('Les mines esoteriques', 'Explorez les mines, déterrez les trésors.', TRUE, 'Lorem-ipsum-dolor-sit-amet.jpg'),
	('ダンジョンクエスト', '魔王を飛ばし、姫様を救う', TRUE, 'Lorem-ipsum-dolor-sit-amet.webp');
```