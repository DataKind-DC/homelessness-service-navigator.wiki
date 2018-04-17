# Services
Categories of resources available to the homelessness population. 

## Services List

**Description**: Returns a list of services

**Method:** `GET`

**Endpoint:** `/api/services/`

**Example Response:**
```
[
    {
        "id": 0,
        "name": "ACCESSIBILITY_SERVICES",
        "url": "http://localhost:8000/api/services/0/"
    },
    {
        "id": 1,
        "name": "ADULT_LITERACY",
        "url": "http://localhost:8000/api/services/1/"
    },
    ...
]
```

* `id`: Database identifier for service (integer)
* `name`: Name of service
* `url`: Endpoint for retrieving service detail 



## Services Detail
**Description**: Returns a single service based on the service id

**Method:** `GET`

**Endpoint:** `/api/services/<service primary key>/`

**Example Request:** `http://localhost:8000/api/services/3/`
* 'service primary key`: Is and integer that represents the database id value or primary key for a service.

**Example Response:**
```
{
    "id": 3,
    "name": "ASSESSMENT",
    "url": "http://localhost:8000/api/services/3/"
}
```

* `id`: Database identifier for service (integer)
* `name`: Name of service
* `url`: Endpoint for retrieving service detail 


# Organizations
Organizations that provide services available to the homeless population.

## Organizations List

**Description**: Returns a list of organizations

**Method:** `GET`

**Endpoint:** `/api/organizations/`

**Query Params:**
Users can filter on the list using query params in the endpoint.

* **name**: 
  * Example: `/api/organizations/?name=Organization Name`
  * Returns any organization whose name matches the name query param
* **zipcode**: 
  * Example: `/api/organizations/?zipcode=20002`
  * Returns any organization whose address's ZipCode matches the 5-digit ZipCode query param
* **state**: 
  * Example: `api/organizations/?state=DC`
  * Returns any organization whose address's state abbreviation matches the state query param
* **services**: `/api/organizations/?services=COMPUTERS,MEALS` 
  * Examples: `/api/organizations/?services=HOUSING`, `/api/organizations/?services=COMPUTERS,MEALS` 
  * Returns any organization that contains _ANY_ of the organizations in the query param

Users can combine query params to filter down the list even more. 
For example the query: `/api/organizations/?zipcode=20002&services=COMPUTERS,MEALS`
returns organizations in the ZipCode 20001 _AND_ also provides computers _OR_ meals services.

**Example Response:**
```
[
    {
        "id": 0,
        "name": "National Portrait Gallery",
        "url": "https://dcdhs.dc.gov/page/downtown-washington-dc-public-restrooms",
        "phone_number": null,
        "street": "8TH STREET NW AND F STREET NW",
        "zipcode": null,
        "city": "WASHINGTON",
        "state": "DC",
        "services": [
            "PUBLIC_RESTROOMS"
        ]
    },
    {
        "id": 1,
        "name": "Pathways to Housing",
        "url": "https://www.pathwaystohousingdc.org/",
        "phone_number": null,
        "street": "101 Q STREET NE",
        "zipcode": 20002,
        "city": "WASHINGTON",
        "state": "DC",
        "services": [
            "CASE_MANAGEMENT",
            "HOUSING",
            "HOUSING_NAVIGATION",
            "MEDICAL_SERVICES",
            "MENTAL_HEALTH",
            "SUPPORTED_EMPLOYMENT"
        ]
    },
    ...
]
```
* `id`: Database identifier for organization (integer)
* `name`: Name of organization 
* `url`: Website url for organization
* `phone_number`: Phone number for organization
* `street`: Street address of organization
* `zipcode`: 5-digit ZipCode of organization address (integer)
* `city`: City of organization address
* `state`: State abbreviation (2 letter) of organization address
* `services`: List of services the organization provides. A list of all the different services can be found in the service list endpoint

## Organizations Detail

**Description**: Returns a single service based on the service id

**Method:** `GET`

**Endpoint:** `/api/organizations/<organization primary key>/`

**Example Request:** `http://localhost:8000/api/organizations/10/`
* `organization primary key`: Is an integer that represents the database id value or primary key for a organization.

**Example Response:**
```
{
    "id": 317,
    "name": "DC Public Library",
    "url": "https://www.dclibrary.org/node/10364",
    "phone_number": null,
    "street": "1800 GOOD HOPE ROAD SE",
    "zipcode": 20020,
    "city": "WASHINGTON",
    "state": "DC",
    "services": [
        "BORROW_MATERIALS",
        "COMPUTERS",
        "INCOME_TAX_HELP",
        "LIBRARY_CARD",
        "VOCATIONAL_TRAINING"
    ]
}
```
* `id`: Database identifier for organization (integer)
* `name`: Name of organization 
* `url`: Website url for organization
* `phone_number`: Phone number for organization
* `street`: Street address of organization
* `zipcode`: 5-digit ZipCode of organization address (integer)
* `city`: City of organization address
* `state`: State abbreviation (2 letter) of organization address
* `services`: List of services the organization provides. A list of all the different services can be found in the service list endpoint
