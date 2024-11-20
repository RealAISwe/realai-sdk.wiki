**Description:**  
This endpoint allows users to search for active property ads across multiple broker systems. It retrieves a consolidated list of active ads and provides URLs linking directly to each ad on the respective broker's platform.

## Parameters
| Field                | Example               |
|----------------------|-----------------------|
| **street_name**      | Drottninggatan        |
| **street_number**    | 12B                  |
| **apartment_number** | 3A                   |
| **postcode**         | 111 51               |
| **city**             | Stockholm            |
| **municipality**     | Stockholm Kommun     |
| **country**          | Sweden               |

**Method:** `GET`

**Response:**  
- **200 OK**: Returns a JSON array of ads, each containing details such as title, description, and a direct URL to the listing.  
- **Example Response:**
```json
{
  "ads": [
    {
      "title": "Modern Apartment in Stockholm",
      "description": "A 2-bedroom apartment located in central Stockholm.",
      "address": {
        "street_name": "Drottninggatan",
        "street_number": "12B",
        "apartment_number": "3A",
        "postcode": "111 51",
        "city": "Stockholm",
        "municipality": "Stockholm Kommun",
        "country": "Sweden"
      },
      "url": "https://examplebroker.com/ad/12345"
    },
    {
      "title": "Cozy House in Gothenburg",
      "description": "A charming 3-bedroom house in a quiet neighborhood.",
      "address": {
        "street_name": "Kungsgatan",
        "street_number": "45A",
        "apartment_number": null,
        "postcode": "411 15",
        "city": "Gothenburg",
        "municipality": "Göteborgs Kommun",
        "country": "Sweden"
      },
      "url": "https://anotherbroker.com/ad/67890"
    }
  ]
}

```

