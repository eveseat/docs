![SeAT](https://i.imgur.com/aPPOxSK.png)

# SeAT API

## Introduction

SeAT has a REST API which other tools can use to read the data SeAT has collected, and to manage users, roles and squads.
All endpoints live at `<seat url>/api/v2`, where `<seat url>` is the address of your SeAT instance.

This page explains how to connect, page through results and filter them.
For the list of endpoints and what they return, open the API reference on your own instance at `<seat url>/api/documentation`.

!!! warning "api-docs.json"
    If the API reference complains about a file called `api-docs.json`, run `php artisan l5-swagger:generate`.

## Creating a token

Every request needs a token. Only administrators can create one:

1. Open `SeAT API` in the sidebar.
2. Enter a comment, so you can tell later what the token is for.
3. Enter the IP address which will be sending the requests.
4. Click `Generate`. The token appears in the list of current tokens.

The IP address has to match exactly, ranges are not supported. `0.0.0.0` allows any address.

!!! danger
    A token has no permissions of its own. Whoever holds it can read everything the API offers and change users, roles and squads.
    Only use `0.0.0.0` if you have no other choice, and delete tokens you no longer need.

The `Logs` button next to a token shows the requests made with it, including refused ones and the address they came from.
This is the easiest way to find out which IP address SeAT sees.

## Making a request

Send the token in the `X-Token` header:

```bash
curl -H "X-Token: YOUR_TOKEN" "https://seat.example.com/api/v2/users"
```

Responses are always JSON. If you send an `Accept` header, it must be `application/json` or `*/*`.

Requests with a body must use JSON as well:

```bash
curl -X POST -H "X-Token: YOUR_TOKEN" -H "Content-Type: application/json" \
  -d '{"title": "Fleet Commander"}' \
  "https://seat.example.com/api/v2/roles"
```

## Paging

Most lists return 15 results per page. Use `page` to get the others:

```bash
curl -H "X-Token: YOUR_TOKEN" "https://seat.example.com/api/v2/character/wallet-journal/90000001?page=2"
```

Next to `data`, the response tells you where you are:

```json
{
  "data": [],
  "links": {
    "first": "https://seat.example.com/api/v2/character/wallet-journal/90000001?page=1",
    "last": "https://seat.example.com/api/v2/character/wallet-journal/90000001?page=3",
    "prev": "https://seat.example.com/api/v2/character/wallet-journal/90000001?page=1",
    "next": "https://seat.example.com/api/v2/character/wallet-journal/90000001?page=3"
  },
  "meta": {
    "current_page": 2,
    "last_page": 3,
    "per_page": 15,
    "total": 40
  }
}
```

To read a whole list, raise `page` until you reach `meta.last_page`.

!!! warning
    On some lists, the addresses under `links` leave out your `$filter`. If you use one, send it again with every page.

## Filtering

Most character, corporation and alliance lists accept a `$filter` parameter. The API reference shows which ones do.

A condition is a field, an operator and a value. Let your tool encode the filter for the URL, as `curl` does here:

```bash
curl -G -H "X-Token: YOUR_TOKEN" \
  --data-urlencode "\$filter=ref_type eq 'bounty_prizes' and amount gt 1000000" \
  "https://seat.example.com/api/v2/character/wallet-journal/90000001"
```

| Operator | Meaning                  |
|----------|--------------------------|
| `eq`     | equal to                 |
| `ne`     | not equal to             |
| `gt`     | greater than             |
| `ge`     | greater than or equal to |
| `lt`     | less than                |
| `le`     | less than or equal to    |

Use the field names shown in the API reference. Fields inside a nested object can't be used.

### Combining conditions

Join conditions with `and` and `or`. Without brackets, `and` goes before `or`. Add brackets when you need something else:

```text
(ref_type eq 'bounty_prizes' or ref_type eq 'player_donation') and amount gt 1000000
```

### Text

Put text in single quotes. If the text contains an apostrophe, write it twice:

```text
name eq 'Bob''s Rifter'
```

### Dates

Dates in SeAT are in UTC. A date without a time zone is read as UTC, and one with a time zone is converted for you.
These all mean the same moment:

```text
date ge '2026-12-05 12:00:00'
date ge '2026-12-05T12:00:00Z'
date ge '2026-12-05T14:00:00+02:00'
```

!!! warning
    In a URL, a plain `+` means a space. If you build the URL yourself, write it as `%2B`.

## Errors

Check the HTTP status of every response:

| Code | Meaning                                                                                                                         |
|------|---------------------------------------------------------------------------------------------------------------------------------|
| 200  | The request was successful.                                                                                                     |
| 400  | SeAT can't read the `$filter`, for example because of an unknown operator or a missing quote or bracket.                        |
| 401  | The token is missing or wrong, or the request came from an address the token doesn't allow. Check the token's logs.             |
| 404  | The endpoint or the requested item doesn't exist.                                                                               |
| 406  | The `Accept` header asks for something other than JSON.                                                                         |
| 415  | The request has a body which isn't sent as `application/json`.                                                                  |
| 422  | Some of the values you sent are missing or invalid. The response lists them under `errors`.                                     |
| 500  | Something went wrong in SeAT. This also happens if the `$filter` uses a field which doesn't exist. Check the [log files].       |

[log files]: ../troubleshooting.md#checking-log-files
