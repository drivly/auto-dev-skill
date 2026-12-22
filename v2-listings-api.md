# V2 Vehicle Listings API (Free — included; $0.0015/call Growth, $0.001/call Scale)

## Search Listings
**GET** `https://api.auto.dev/listings`

Returns paginated array of vehicle listings.

### Pagination
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `page` | number | 1 | Page number |
| `limit` | number | — | Results per page. Capped by plan: Free 20, Growth 100, Scale 500 |
| `sort` | string | `updatedAt.desc` | `field.direction`: price, miles, year, createdAt or updatedAt. One field only |
| `includes` | string | — | `total` adds the match count, `facets` adds bucketed counts |

### Location Filters
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `zip` | string | — | 5-digit ZIP center point |
| `distance` | number | 50 | Radius in miles from ZIP |

### Vehicle Filters
| Param | Type | Description |
|-------|------|-------------|
| `vehicle.make` | string | Manufacturer (comma-separated) |
| `vehicle.model` | string | Model name (comma-separated) |
| `vehicle.year` | string | Year or range: `2022-2025` |
| `vehicle.trim` | string | Trim level (comma-separated) |
| `vehicle.bodyStyle` | string | SUV, Car, Truck, Minivan, Van |
| `vehicle.type` | string | Sedan, Coupe, Convertible, Hatchback, Wagon, Crossover, Truck; also RV, Motorcycle, Trailer |
| `vehicle.fuel` | string | Gasoline, Hybrid, Electric, Plug-In Hybrid, Diesel |
| `vehicle.seats` | string | Number or range: `7-8` |
| `vehicle.engine` | string | Whole value; use `2.0L*` to match the start |
| `vehicle.transmission` | string | Automatic, Manual |
| `vehicle.drivetrain` | string | AWD, FWD, RWD, 4WD |
| `vehicle.exteriorColor` | string | Whole name; use `*white*` to match part |
| `vehicle.interiorColor` | string | Interior color |
| `vehicle.doors` | string | 2, 4, or 5 |
| `vehicle.squishVin` | string | First 11 VIN chars |

### Listing Filters
| Param | Type | Description |
|-------|------|-------------|
| `retailListing.price` | string | Price range: `10000-50000` |
| `retailListing.miles` | string | Mileage range |
| `retailListing.state` | string | State abbreviation: `FL`, `CA` |
| `retailListing.used` | boolean | `true` used only, `false` new only |
| `retailListing.cpo` | boolean | Certified pre-owned |
| `dealerId` | string | One dealer's cars, by the id from `/dealers` |
| `dealerZip`, `dealerRadius` | string | Dealers in a ZIP code, or within miles of it |
| `history.accidents` | boolean | `false` for no reported accidents |
| `history.oneOwner` | boolean | `true` for one owner |
| `wholesaleListing.buyNowPrice` | string | Wholesale price range |
| `wholesaleListing.state` | string | State abbreviation |
| `wholesaleListing.miles` | string | Mileage range |

### Negation Filters
Append `.not` to exclude values:
`vehicle.fuel.not=*gas*,diesel`

### Response Fields
```json
{
  "data": [{
    "vin": "string",
    "createdAt": "YYYY-MM-DD HH:MM:SS",
    "location": [longitude, latitude],
    "online": true,
    "vehicle": {
      "year": 2026, "make": "string", "model": "string",
      "trim": "string", "series": "string", "style": "string",
      "bodyStyle": "string", "type": "string",
      "drivetrain": "AWD|FWD|RWD|4WD",
      "engine": "string", "cylinders": 6,
      "transmission": "string", "fuel": "string",
      "exteriorColor": "string", "interiorColor": "string",
      "doors": 4, "seats": 8,
      "baseMsrp": 38800, "baseInvoice": 37830,
      "confidence": 0.995, "squishVin": "string"
    },
    "retailListing": {
      "price": 39520, "miles": 5,
      "dealer": "string", "city": "string",
      "state": "FL", "zip": "string",
      "used": false, "cpo": false,
      "vdp": "https://...", "carfaxUrl": "https://...",
      "primaryImage": "https://...", "photoCount": 12
    },
    "wholesaleListing": null,
    "history": { "accidents": false, "accidentCount": 0, "oneOwner": true, "ownerCount": 1, "usageType": "Personal Use" }
  }]
}
```

`history` is null for a car with no history report. The history filters leave those cars out.

## Get Single Listing
**GET** `https://api.auto.dev/listings/{vin}`

Returns `{ "data": { single listing object } }` with same fields as above.

## Common Patterns

**New cars under $40k in California:**
`/listings?vehicle.year=2025-2026&retailListing.price=1-40000&retailListing.state=CA`

**Used SUVs near Miami:**
`/listings?zip=33132&distance=50&vehicle.bodyStyle=SUV&retailListing.miles=1-50000`

**Exclude gas vehicles:**
`/listings?vehicle.fuel.not=*gas*`
