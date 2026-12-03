# Part 5 — Publish and Prove It with GraphQL

**Site:** `falcon-mahmoudahmed`  
**Environment:** `academy-dev`  
**Language:** English (`en`)  
**API:** Delivery GraphQL

---

## Query A — AlUla Destination Page Layout

### Query

```graphql
query {
  layout(
    site: "falcon-mahmoudahmed"
    routePath: "/destinations/alula"
    language: "en"
  ) {
    item {
      rendered
    }
  }
}
```

### Result (shortened)

```json
{
  "data": {
    "layout": {
      "item": {
        "rendered": {
          "sitecore": {
            "context": {
              "site": {
                "name": "falcon-mahmoudahmed"
              },
              "language": "en",
              "itemPath": "/Destinations/AlUla"
            },
            "route": {
              "name": "AlUla",
              "displayName": "AlUla",
              "fields": {
                "Title": {
                  "value": "AlUla"
                },
                "Meta Title": {
                  "value": "AlUla – Discover Saudi Arabia"
                },
                "Meta Description": {
                  "value": "Explore AlUla, a remarkable destination in Saudi Arabia known for its ancient heritage and stunning landscapes."
                }
              },
              "placeholders": {
                "headless-main": [
                  {
                    "componentName": "RichText",
                    "dataSource": "06e1d16e-75a6-47ab-8cef-cc09e9129b7b",
                    "isContentResolved": true,
                    "fields": {
                      "Text": {
                        "value": "<p><span><strong>Discover AlUla</strong></span></p><p><span>Explore AlUla, a destination rich in ancient history and breathtaking landscapes.</span></p><p><span>Experience remarkable heritage sites, dramatic desert scenery, and unforgettable cultural experiences.</span></p>"
                      }
                    }
                  },
                  {
                    "componentName": "Hero",
                    "dataSource": "{8B6065EC-3328-4C70-AC16-ACECA02F014D}",
                    "isContentResolved": true,
                    "params": {
                      "Dark Background": "1"
                    },
                    "fields": {
                      "Heading": {
                        "value": "AlUla"
                      },
                      "Text": {
                        "value": ""
                      },
                      "Image": {
                        "value": {}
                      }
                    }
                  }
                ]
              }
            }
          }
        }
      }
    }
  }
}
```

**What it shows:** The Delivery API successfully returned the published AlUla page layout, including its SEO fields, resolved RichText component, and custom Hero component. The Hero heading is AlUla and its Dark Background parameter is enabled.

---

## Query B — Summer Special Offer and Destination Reference

### Query

```graphql
query {
  item(
    path: "/sitecore/content/mahmoudahmed/falcon-mahmoudahmed/Data/Offers/Summer Special"
    language: "en"
  ) {
    name
    title: field(name: "Title") {
      value
    }
    discount: field(name: "Discount Percentage") {
      value
    }
    destination: field(name: "Destination") {
      jsonValue
    }
  }
}
```

### Result (shortened)

```json
{
  "data": {
    "item": {
      "name": "Summer Special",
      "title": {
        "value": "Summer Special"
      },
      "discount": {
        "value": "20"
      },
      "destination": {
        "jsonValue": {
          "id": "827156fa-9bf2-4a9c-b24a-82a8eee738c2",
          "url": "/Data/Destinations/AlUla",
          "name": "AlUla",
          "fields": {
            "Name": {
              "value": "AlUla"
            },
            "From Price": {
              "value": 1450
            },
            "Airport Code": {
              "value": "ULH"
            },
            "Region": {
              "name": "Gulf"
            },
            "Airport": {
              "name": "AlUla",
              "fields": {
                "Name": {
                  "value": "AlUla"
                },
                "City": {
                  "value": "AlUla"
                },
                "Code": {
                  "value": "ULH"
                }
              }
            }
          }
        }
      }
    }
  }
}
```

**What it shows:** The Delivery API returned the Summer Special offer with a 20% discount and a Destination reference to AlUla. The destination data also includes its price, airport code, region, and associated airport.

---

## Query C — All Destinations and Their Prices

### Query

```graphql
query {
  item(
    path: "/sitecore/content/mahmoudahmed/falcon-mahmoudahmed/Data/Destinations"
    language: "en"
  ) {
    name
    children {
      results {
        name
        price: field(name: "From Price") {
          value
        }
      }
    }
  }
}
```

### Result

```json
{
  "data": {
    "item": {
      "name": "Destinations",
      "children": {
        "results": [
          {
            "name": "AlUla",
            "price": {
              "value": "1450"
            }
          },
          {
            "name": "Amman",
            "price": {
              "value": "1000"
            }
          },
          {
            "name": "Cairo",
            "price": {
              "value": "980"
            }
          },
          {
            "name": "Dubai",
            "price": {
              "value": "1200"
            }
          },
          {
            "name": "Istanbul",
            "price": {
              "value": "1100"
            }
          },
          {
            "name": "Jeddah",
            "price": {
              "value": "690"
            }
          },
          {
            "name": "London",
            "price": {
              "value": "2500"
            }
          },
          {
            "name": "Paris",
            "price": {
              "value": "2800"
            }
          },
          {
            "name": "Riyadh",
            "price": {
              "value": "850"
            }
          },
          {
            "name": "Rome",
            "price": {
              "value": "2300"
            }
          }
        ]
      }
    }
  }
}
```

**What it shows:** The Delivery API returned all ten destination items and their From Price values from the Destinations folder.

---

## Preview vs Delivery Verification

To verify the difference between Preview and Delivery APIs, I changed the Destination field of the Summer Special offer from AlUla to Jeddah and saved the item without publishing it.

| Test | Preview API | Delivery API |
|---|---|---|
| Before publishing | Jeddah | AlUla |
| After publishing | Jeddah | Jeddah |

**Observation:**

The Preview API displayed the saved, unpublished change immediately, while the Delivery API continued to return the previously published AlUla reference. After publishing the Summer Special offer, the Delivery API returned Jeddah.

This confirms that Preview can retrieve saved authoring content, while Delivery reflects published content.

---

## Final Verification

All three Delivery GraphQL queries executed successfully.

- Query A returned the AlUla page layout with its RichText and Hero components resolved.
- Query B returned the Summer Special offer and its AlUla destination reference.
- Query C returned all ten destinations and their From Price values.
- The Preview vs Delivery test demonstrated the difference between saved authoring content and published content.