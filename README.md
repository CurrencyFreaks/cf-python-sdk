# CurrencyFreaks Python SDK

[![PyPI](https://img.shields.io/pypi/v/currencyfreaks)](https://pypi.org/project/currencyfreaks/)

The official Python SDK for the [CurrencyFreaks API](https://currencyfreaks.com): latest and historical exchange rates for 1000+ fiat currencies, cryptocurrencies and metals, plus currency conversion, time series, fluctuation, OHLC, average rates and IP to currency.

- Typed Pydantic models for every response
- A sync client and an async client
- Retries, timeouts and typed errors come built in
- Includes the free [Open Rates API](https://currencyfreaks.com/open-rates-api)

## Install

```sh
pip install currencyfreaks
```

Python 3.10 or later.

## Quick start

Sign up at [currencyfreaks.com](https://currencyfreaks.com/signup) to get an API key, then:

```python
import os
from currencyfreaks import CurrencyfreaksApi

client = CurrencyfreaksApi()
apikey = os.environ["CURRENCYFREAKS_API_KEY"]

latest = client.get_latest_rates(apikey=apikey, symbols=["EUR", "GBP", "PKR"])
print(latest.rates)  # {'EUR': '0.932662', 'GBP': '0.782197', 'PKR': '276.028723'}

conversion = client.convert_latest(apikey=apikey, from_="USD", to="PKR", amount=100)
print(conversion.converted_amount)  # 27602.872
```

Pass the API key as `apikey` on each call. The client holds no key. Keep the key on your server, and never ship it in browser or mobile code.

## Methods

| Method | What it returns | API key |
|---|---|---|
| `get_latest_rates(apikey, base=None, symbols=None)` | Latest rates of all currencies, or only `symbols` | yes |
| `get_historical_rates(apikey, date, base=None, symbols=None)` | Rates on a past date | yes |
| `get_time_series(apikey, start_date, end_date=None, base=None, symbols=None)` | Daily rates between two dates (up to 1 year) | yes |
| `get_ohlc_rates(apikey, date, base=None, symbols=None)` | Open, high, low and close on a date | yes |
| `get_fluctuation(apikey, start_date, end_date=None, base=None, symbols=None)` | Start rate, end rate and change between two dates | yes |
| `get_average_rates(apikey, start_date, end_date=None, base=None, symbols=None, period=None)` | Average, min and max rate per `"month"`, `"quarter"`, `"year"` or `"total"` | yes |
| `convert_latest(apikey, from_, to, amount=None)` | An amount converted at the latest rate | yes |
| `convert_historical(apikey, date, from_, to, amount=None)` | An amount converted at a past date's rate | yes |
| `convert_to_ip_currency(apikey, from_, ip=None, amount=None)` | An amount converted to the currency of an IP address (the caller's IP if `ip` is left out) | yes |
| `get_supported_currencies()` | Every currency with its name, country, status and date range | no |
| `get_currency_symbols()` | Currency code to name | no |
| `get_historical_data_limits()` | The first and last date with data for each currency | no |
| `get_open_rates(base=None, date=None)` | Free daily reference rates from the Open Rates API | no |

- All parameters are keyword-only. `from` is a Python keyword, so the SDK names it `from_`.
- `base` defaults to USD. `symbols` takes a list (`["EUR", "GBP"]`) or a comma-separated string (`"EUR,GBP"`).
- Dates are `datetime.date` objects, in UTC.
- Some endpoints and parameters need a higher plan. A call your plan does not cover raises `PaymentRequiredError`.

[reference.md](https://github.com/CurrencyFreaks/cf-python-sdk/blob/main/reference.md) documents every method, parameter and response type.

## Rates are strings

Rates and amounts from `api.currencyfreaks.com` are decimal strings such as `"276.0373896666667"`, so no precision is lost. Use `Decimal` for money math:

```python
from decimal import Decimal

pkr = Decimal(latest.rates["PKR"])
```

The Open Rates API returns plain numbers.

## More examples

```python
import datetime as dt

# Rates on a past date, with EUR as the base
past = client.get_historical_rates(apikey=apikey, date=dt.date(2026, 12, 1), base="EUR", symbols="USD,GBP")

# Daily rates for a week
series = client.get_time_series(
    apikey=apikey, start_date=dt.date(2026, 12, 1), end_date=dt.date(2026, 12, 7), symbols="PKR"
)
for day in series.historical_rates_list:
    print(day.date, day.rates["PKR"])

# Monthly average, min and max
avg = client.get_average_rates(
    apikey=apikey, start_date=dt.date(2026, 9, 1), end_date=dt.date(2026, 11, 30), symbols="PKR", period="month"
)
print(avg.average_rates_list[0].rates["PKR"].average_rate)

# The visitor's local currency from their IP
local = client.convert_to_ip_currency(apikey=apikey, from_="USD", ip="85.214.132.117", amount=10)
print(local.to, local.converted_amount)  # EUR 9.3266

# Free Open Rates API
open_rates = client.get_open_rates(base="EUR")
print(open_rates.date, open_rates.rates["USD"])
```

## Async client

`AsyncCurrencyfreaksApi` has the same methods, as coroutines:

```python
import asyncio
from currencyfreaks import AsyncCurrencyfreaksApi

async def main() -> None:
    client = AsyncCurrencyfreaksApi()
    latest = await client.get_latest_rates(apikey=apikey, symbols="EUR")
    print(latest.rates)

asyncio.run(main())
```

## Errors

An error response from the API raises a subclass of `ApiError`. `body` holds the API's error object.

```python
from currencyfreaks import NotFoundError, PaymentRequiredError, UnauthorizedError
from currencyfreaks.core.api_error import ApiError

try:
    client.get_latest_rates(apikey=apikey, symbols="EUR")
except UnauthorizedError:
    print("Check your API key")
except PaymentRequiredError:
    print("Your plan does not include this endpoint")
except NotFoundError as e:
    print(e.body["message"])
except ApiError as e:
    print(e.status_code, e.body)
```

| Status | Error class | Typical cause |
|---|---|---|
| 400 | `BadRequestError` | Missing API key, wrong date format, invalid IP, a range longer than allowed |
| 401 | `UnauthorizedError` | Invalid API key |
| 402 | `PaymentRequiredError` | The endpoint or parameter needs a higher plan |
| 404 | `NotFoundError` | Unknown currency, or no data for that date |
| 429 | `TooManyRequestsError` | Rate limit or request quota reached |
| other | `ApiError` | Any other error status, including 5xx |

Timeouts and network failures raise the underlying `httpx` exception, such as `httpx.TimeoutException`.

## Retries and timeouts

Requests that fail with 408, 409, 429 or 5xx are retried twice with exponential backoff. Requests time out after 60 seconds. You can change either for the whole client or for one call:

```python
client = CurrencyfreaksApi(max_retries=0, timeout=10.0)

client.get_latest_rates(apikey=apikey, request_options={"max_retries": 3, "timeout": 30})
```

## Raw response

```python
response = client.with_raw_response.get_latest_rates(apikey=apikey)
print(response.status_code, response.headers["content-type"])
print(response.data.rates)
```

To use a proxy or your own transport, pass `httpx_client=httpx.Client(...)` to the client (`httpx.AsyncClient` for the async client).

## Links

- [API documentation](https://currencyfreaks.com/documentation)
- [Get an API key](https://currencyfreaks.com/signup)
- [Node.js SDK](https://github.com/CurrencyFreaks/cf-typescript-sdk)

This SDK is generated with [Fern](https://buildwithfern.com) from the CurrencyFreaks OpenAPI spec. Please report problems as [issues](https://github.com/CurrencyFreaks/cf-python-sdk/issues). Do not open pull requests that change the generated code, because the next generation overwrites it.
