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
<img width="406" alt="Screenshot 2024-07-27 at 12 09 51" src="https://github.com/user-attachments/assets/3573b9a0-91a2-4a76-bb4d-9092982acad8">

### Logical Data Model
<img width="486" alt="Screenshot 2024-07-27 at 12 12 32" src="https://github.com/user-attachments/assets/76faee5f-e46a-48c0-8d78-7bfa3cc478db">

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

### DML