## Summary

You can use the HDX API to find datasets and to read their details in your own tools. This page covers two endpoints. Both endpoints only read data. They do not change anything on HDX. You do not need to sign in.

**[Open the full API documentation on SwaggerHub](https://app.swaggerhub.com/apis/acemulti/hdx-dataset-api/1.0.0)**

## Endpoints

| Endpoint | What it does | Benefit | Written by |
|---|---|---|---|
| **GET /package_search** | Finds the datasets that match your words or your filters | Find the right dataset without opening many pages | Macwilliam Appianing |
| **GET /package_show** | Returns the details of one dataset, with its files | Get the title, the description and the download links of one dataset | Macwilliam Appianing |

## Where to start

1. Use **GET /package_search** to find a dataset. Look at the `name` of each result.
2. Use that `name` as the `id` in **GET /package_show**. You then get the details and the files of that dataset.

## Key terms

| Term | Meaning |
|---|---|
| **Endpoint** | One address that answers one kind of question |
| **Parameter** | A setting that you add to the address, after the `?` |
| **Dataset** | A group of files about one topic. The API calls it a `package`. |
| **Resource** | One file in a dataset |
| **Name** | The short name of a dataset in its address, for example `cod-ab-pak` |
| **ISO3 code** | The three-letter code of a country, for example `uga` for Uganda |
| **JSON** | The text format of the answers |

## Parameters of GET /package_search

| Parameter | What it does | Default | Example |
|---|---|---|---|
| `q` | The words to search for | All datasets | `food` |
| `fq` | A filter, written as `field:value` | None | `groups:uga` |
| `rows` | The number of datasets to return. The maximum is 1000. | 10 | `2` |
| `start` | The number of datasets to skip. Use it to get the next page. | 0 | `2` |
| `sort` | The order of the results | `score desc, last_modified desc` | `metadata_modified desc` |

> **Tip:** For a country, use the ISO3 code. The filter `groups:uga` returns 334 datasets. The filter `groups:uganda` returns 0 datasets, and it shows no error.

## Parameter of GET /package_show

| Parameter | What it does | Required | Example |
|---|---|---|---|
| `id` | The short name of the dataset. You can also use the long id. | Yes | `cod-ab-pak` |

## Example requests

Search for datasets about food. Return one result:

```
https://data.humdata.org/api/3/action/package_search?q=food&rows=1
```

Get the next two datasets:

```
https://data.humdata.org/api/3/action/package_search?q=food&rows=2&start=2
```

Find the datasets for Uganda:

```
https://data.humdata.org/api/3/action/package_search?fq=groups:uga&rows=1
```

Show one dataset:

```
https://data.humdata.org/api/3/action/package_show?id=cod-ab-pak
```

## Responses

The answers are in **JSON**. Each answer has a `success` field. The value is `true` when the request worked.

| Case | What you see |
|---|---|
| Search finds datasets | `"success": true` and a `count` above 0 |
| Search finds nothing | `"success": true`, `"count": 0` and an empty `results` list |
| Dataset does not exist | Code `404`, `"success": false` and `"__type": "Not Found Error"` |

## Limit

You can send 60 requests per minute without a token.

For all parameters, answers and examples, see the **[full API documentation on SwaggerHub](https://app.swaggerhub.com/apis-docs/acemulti/hdx-dataset-api/1.0.0)**.