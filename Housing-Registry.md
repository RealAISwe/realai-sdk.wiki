# Description

## Input features
| Field name | Type | Example | Description | Used for | Importance |
| ------------- | ------------- | ------------- | ------------- |------------- |------------- |
| universal_property_id | Type | Example | Description | Used for | Importance |
| unparsed_address | Type | Example | Description | Used for | Importance |
| street_name | Type | Example | Description | Used for | Importance |
| street_number | Type | Example | Description | Used for | Importance |
| street_suffix | Type | Example | Description | Used for | Importance |
| is_meter_address...  | Type | Example | Description | Used for | Importance |
| postal_code | Type | Example | Description | Used for | Importance |
| postal_city| Type | Example | Description | Used for | Importance |
| apartment_number... | Type | Example | Description | Used for | Importance |
| property_sub_type | string | 'SingleFamilyResidence' | Building structure type of home. Accepted values are 'Apartment', 'SingleFamilyResidence', 'Townhouse', 'Duplex', 'Terraced', 'Cabin', 'Farm' | All | Necessary
| occupant_type | string | 'Owner' | Ownership type of home. Accepted values are 'Owner', 'TenantOwnership' | All | Necessary
| house_number... | Type | Example | Description | Used for | Importance |

| living_area | int | 75 | Living area of home in square meters | All |Necessary
| rooms_total | int | 4 | Number of rooms in home | Apartment |Low
| year_built | int | 1950 | Building construction year | All |High
| latitude | decimal | 59.405589 | Latitude of current residence | All |Necessary
| longitude | decimal | 18.323536 | Longitude of current residence | All |Necessary
| floor... | Type | Example | Description | Used for | Importance |
| floors... | Type | Example | Description | Used for | Importance |



### Note on property_sub_type
We follow the RESO standard to the largest possible extent. However, the Swedish house types "kedjehus" ('chain house') and "radhus" ('row house') are not separated in the RESO standard. We use 'Terraced' for "kedjehus" and 'Townhouse' for "radhus". The difference is that for a "kedjehus" there is a building, usually a garage, between the houses that is connecting them.

### Notes on occupant_type
- Many homes are classed as "unknown". Most of them are rentals.
- New homes are sometimes "unknown". It might take a while before they get the right classification. 
- Single family houses that are labeled "unknown" are usually owned by a legal entity
- For valuation purposes, a single family house with unknown occupant type can still be valued as if it was owned by a private individual


# Model Usage

## SDK

```python
import modelmarket as mm
import pandas as pd

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")

# Perform inference and get the predicted value
```
