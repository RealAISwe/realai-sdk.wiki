# Description

## Input features
| Field name | Type | Example | Description | Used for |
| ------------- | ------------- | ------------- | ------------- |------------- |
| universal_property_id | Type | Example | Description | All |
| unparsed_address | Type | Example | Description | All |
| street_name | Type | Example | Description | All |
| street_number | Type | Example | Description | All |
| street_suffix | Type | Example | Description | All |
| is_meter_address...  | Type | Example | Description | All |
| postal_code | Type | Example | Description | All |
| postal_city| Type | Example | Description | All |
| apartment_number... | Type | Example | Description | Apartment |
| property_sub_type | string | 'SingleFamilyResidence' | Building structure type of home. Accepted values are 'Apartment', 'SingleFamilyResidence', 'Townhouse', 'Duplex', 'Terraced', 'Cabin', 'Farm' | All | Necessary
| occupant_type | string | 'Owner' | Ownership type of home. Accepted values are 'Owner', 'TenantOwnership' | All | 
| house_number... | Type | Example | Description | All |
| living_area | int | 75 | Living area of home in square meters | All | 
| rooms_total | int | 4 | Number of rooms in home | Apartment... |
| year_built | int | 1950 | Building construction year | All |
| latitude | decimal | 59.405589 | Latitude of current residence | All |
| longitude | decimal | 18.323536 | Longitude of current residence | All |
| floor... | Type | Example | Description | Apartment |
| floors... | Type | Example | Description | Apartment |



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
