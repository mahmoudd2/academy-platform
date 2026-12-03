# Falcon Air — Content Model

## 1. Overview

This document describes the custom content model implemented for the Falcon Air website as part of the Sessions 3–4 assignment.

The model supports destinations, airports, regions, promotional offers, SEO metadata, and a reusable Hero component.

The custom templates are stored under:

`/sitecore/templates/Project/mahmoudahmed`

## 2. Templates and Fields

### 2.1 _Seo

**Purpose:** Provides reusable SEO metadata fields for pages.

| Field | Type | Storage |
|---|---|---|
| Meta Title | Single-Line Text | Versioned |
| Meta Description | Multi-Line Text | Versioned |

### 2.2 Region

**Purpose:** Represents a geographical region used to group airports and destinations.

| Field | Type | Storage |
|---|---|---|
| Name | Single-Line Text | Versioned |

**Standard Values:**
- Name: `$name`

### 2.3 Airport

**Purpose:** Represents an airport associated with a city and region.

| Field | Type | Storage |
|---|---|---|
| Name | Single-Line Text | Versioned |
| Code | Single-Line Text | Shared |
| City | Single-Line Text | Versioned |
| Region | Droplink | Shared |

**Field configuration:**
- Code uses the regular expression `^[A-Z]{3}$`.
- Validation message: `Use a 3-letter IATA code.`
- Region source: `/sitecore/content/mahmoudahmed/falcon-mahmoudahmed/Data/Regions`

### 2.4 Destination

**Purpose:** Represents a travel destination and its associated content and airport information.

| Field | Type | Storage |
|---|---|---|
| Name | Single-Line Text | Versioned |
| Summary | Multi-Line Text | Versioned |
| Description | Rich Text | Versioned |
| Hero Image | Image | Versioned |
| From Price | Number | Shared |
| Airport Code | Single-Line Text | Shared |
| Region | Droplink | Shared |
| Airport | Droplink | Shared |

**Field sources:**
- Region source: `/sitecore/content/mahmoudahmed/falcon-mahmoudahmed/Data/Regions`
- Airport source: `/sitecore/content/mahmoudahmed/falcon-mahmoudahmed/Data/Airports`

### 2.5 Offer

**Purpose:** Represents a promotional offer associated with a destination.

| Field | Type | Storage |
|---|---|---|
| Title | Single-Line Text | Versioned |
| Destination | Droplink | Shared |
| Discount Percentage | Integer | Shared |
| Valid From | Date | Shared |
| Valid Until | Date | Shared |
| Terms | Rich Text | Versioned |

**Field configuration:**
- Destination source: `/sitecore/content/mahmoudahmed/falcon-mahmoudahmed/Data/Destinations`

**Standard Values:**
- Title: `$name`
- Valid From: `$date`

### 2.6 Hero

**Purpose:** Provides the datasource template for the custom Hero rendering.

| Field | Type | Storage |
|---|---|---|
| Heading | Single-Line Text | Versioned |
| Text | Multi-Line Text | Versioned |
| Image | Image | Versioned |

**Standard Values:**
- Heading: `$name`

### 2.7 Hero Parameters

**Purpose:** Provides presentation settings for the custom Hero rendering.

| Field | Type | Storage |
|---|---|---|
| Dark Background | Checkbox | Versioned |

### 2.8 Page

**Purpose:** Provides the page template used by destination pages. It inherits the `_Seo` template.

| Field | Type | Storage |
|---|---|---|
| Title | Single-Line Text | Versioned |
| Content | Rich Text | Versioned |
| Meta Title | Single-Line Text (inherited from `_Seo`) | Versioned |
| Meta Description | Multi-Line Text (inherited from `_Seo`) | Versioned |

## 3. Standard Values

The following standard values were configured:

| Template | Field | Standard Value |
|---|---|---|
| Region | Name | `$name` |
| Offer | Title | `$name` |
| Offer | Valid From | `$date` |
| Hero | Heading | `$name` |

## 4. Content Structure

The content items are organized under the Falcon Air site:

`/sitecore/content/mahmoudahmed/falcon-mahmoudahmed`

The custom data folders are:

```text
Data
├── Regions
├── Airports
├── Destinations
├── Offers
└── Texts
```

The folders contain the corresponding region, airport, destination, offer, and text datasource items.

The destination pages are organized under:

```text
Home
└── Destinations
    ├── AlUla
    │   └── Data
    │       └── AlUla hero
    └── Jeddah
        └── Data
            └── Jeddah hero
```

## 5. Relationships Between Templates

The content model uses the following relationships:

```mermaid
erDiagram
    REGION ||--o{ AIRPORT : groups
    REGION ||--o{ DESTINATION : groups
    AIRPORT ||--o{ DESTINATION : associated_with
    DESTINATION ||--o{ OFFER : promoted_by
    PAGE ||--|| SEO : inherits
```

- A Region can be associated with multiple Airports.
- A Region can be associated with multiple Destinations.
- A Destination references an Airport.
- An Offer references a Destination.
- The Page template inherits SEO fields from `_Seo`.

## 6. Destination Page Branch

The `Destination Page Branch` is stored under:

`/sitecore/templates/Branches/Project/mahmoudahmed`

It is based on the Falcon Air Page template and creates the following structure:

```text
$name
└── Data
    └── $name hero
```

The branch creates a destination page with a Hero datasource item. This makes it easier to create destination pages with a consistent structure.

## 7. Hero Rendering

The custom Hero JSON Rendering is stored under:

`/sitecore/layout/Renderings/Project/mahmoudahmed/Hero`

Its configuration includes:

- Component Name: `Hero`
- Datasource Template: `/sitecore/templates/Project/mahmoudahmed/Hero`
- Datasource Location: `./Data`
- Parameters Template: `/sitecore/templates/Project/mahmoudahmed/Hero Parameters`
- Placeholder: `headless-main`

The Hero rendering is available through the Falcon Available Renderings group.

The `Dark Background` checkbox controls the rendering's background presentation parameter.

## 8. Design Decision

I used separate Region, Airport, Destination, and Offer templates instead of storing all information in one template.

This makes the content model more reusable and easier to maintain. For example, multiple destinations can reference the same region, and multiple offers can reference destinations without duplicating destination information.

Droplink fields were used for relationships so content authors can select existing items instead of entering references manually. Shared storage was configured for the fields that should remain consistent across language versions, while fields containing language-specific content remain versioned.

## 9. Serialization

The custom Sitecore items are included in the module:

`authoring/mahmoudahmed.module.json`

The module includes five content areas:

- Project templates
- Project branches
- Project renderings
- Site presentation
- Site data

Serialization was tested using:

```bash
dotnet sitecore ser info
dotnet sitecore ser pull -n academy-dev
dotnet sitecore ser validate
```

Validation completed successfully with:

`No errors were detected.`