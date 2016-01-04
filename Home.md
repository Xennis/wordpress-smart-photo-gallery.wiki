Welcome to the smart-photo-gallery wiki!

## API

Endpoint `smart-gallery/api/`

### Request  parameters

#### GET list

Name | Required | Type | Notation
--- | --- | --- | ---
`order` | optional  | string | \<field name>[-desc]
`limit` | optional  | integer | \<value>
`offset` | optional  | integer | \<value>

### Response header parameters

#### GET list

Name | Type | Description
--- | --- | --- | ---
`Content-Type` | string | Content type (e.g. "application/json")
`X-Total-Count` | integer | Total number of elements

#### GET item

Name | Type | Description
--- | --- | --- | ---
`Content-Type` | string | Content type (e.g. "application/json")