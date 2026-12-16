# Reference
<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_latest_rates</a>(...) -> LatestRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the latest exchange rates of all supported currencies, or only the currencies listed in `symbols`. The base is USD unless `base` is given.

**Available on:** all plans. Changing `base` needs a paid plan.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_latest_rates(
    apikey="YOUR_API_KEY",
    base="EUR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**base:** `typing.Optional[str]` — Currency code to use as the base. Case-insensitive. Changing the base needs a paid plan.
    
</dd>
</dl>

<dl>
<dd>

**symbols:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Comma-separated currency codes to return. Leave it out to get all currencies. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">convert_latest</a>(...) -> ConversionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Converts an amount from one currency to another using the latest rate.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.convert_latest(
    apikey="YOUR_API_KEY",
    from_="USD",
    to="PKR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**from:** `str` — Currency code to convert from. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**to:** `str` — Currency code to convert to. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**amount:** `typing.Optional[float]` — Amount to convert. Must be greater than 0.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_historical_rates</a>(...) -> HistoricalRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the exchange rates of one past date. Major fiat currencies go back to 1984-11-28. Newer currencies and crypto start from their own listing date, which `/v2.0/historical-data-limits` returns per currency.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment
import datetime

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_historical_rates(
    apikey="YOUR_API_KEY",
    date=datetime.date.fromisoformat("2026-08-20"),
    base="EUR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**date:** `datetime.date` — A past date, `YYYY-MM-DD`.
    
</dd>
</dl>

<dl>
<dd>

**base:** `typing.Optional[str]` — Currency code to use as the base. Case-insensitive. Changing the base needs a paid plan.
    
</dd>
</dl>

<dl>
<dd>

**symbols:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Comma-separated currency codes to return. Leave it out to get all currencies. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">convert_historical</a>(...) -> ConversionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Converts an amount from one currency to another using the rate of a past date.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment
import datetime

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.convert_historical(
    apikey="YOUR_API_KEY",
    date=datetime.date.fromisoformat("2026-08-20"),
    from_="USD",
    to="PKR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**date:** `datetime.date` — A past date, `YYYY-MM-DD`.
    
</dd>
</dl>

<dl>
<dd>

**from:** `str` — Currency code to convert from. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**to:** `str` — Currency code to convert to. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**amount:** `typing.Optional[float]` — Amount to convert. Must be greater than 0.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_time_series</a>(...) -> TimeSeriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the daily historical rates of every day between `startDate` and `endDate`.

**Available on:** Professional plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment
import datetime

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_time_series(
    apikey="YOUR_API_KEY",
    start_date=datetime.date.fromisoformat("2026-07-01"),
    end_date=datetime.date.fromisoformat("2026-07-07"),
    base="EUR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `datetime.date` — Start of the range, `YYYY-MM-DD`. Cannot be after today or after `endDate`.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — End of the range, `YYYY-MM-DD`. Defaults to the day before today.
    
</dd>
</dl>

<dl>
<dd>

**base:** `typing.Optional[str]` — Currency code to use as the base. Case-insensitive. Changing the base needs a paid plan.
    
</dd>
</dl>

<dl>
<dd>

**symbols:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Comma-separated currency codes to return. Leave it out to get all currencies. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_ohlc_rates</a>(...) -> OhlcResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the open, high, low and close rate of each currency for one finished day (00:01 to 00:00 UTC), so `close` equals that date's historical rate. Data starts on 2020-04-19.

**Available on:** Starter plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment
import datetime

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_ohlc_rates(
    apikey="YOUR_API_KEY",
    date=datetime.date.fromisoformat("2026-11-27"),
    base="EUR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**date:** `datetime.date` — A finished day from 2020-04-19 onward, `YYYY-MM-DD`. Today returns 404.
    
</dd>
</dl>

<dl>
<dd>

**base:** `typing.Optional[str]` — Currency code to use as the base. Case-insensitive. With a non-USD base, `open` and `close` are exact, and `high` and `low` are the widest possible bounds, because the minute of each extreme is not known.
    
</dd>
</dl>

<dl>
<dd>

**symbols:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Comma-separated currency codes to return. Leave it out to get all currencies. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_fluctuation</a>(...) -> FluctuationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the start rate, end rate, absolute change and percentage change of each currency between `startDate` and `endDate`.

**Available on:** Professional plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment
import datetime

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_fluctuation(
    apikey="YOUR_API_KEY",
    start_date=datetime.date.fromisoformat("2026-07-01"),
    end_date=datetime.date.fromisoformat("2026-07-07"),
    base="EUR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `datetime.date` — Start of the range, `YYYY-MM-DD`. Cannot be after today or after `endDate`.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — End of the range, `YYYY-MM-DD`. Defaults to the day before today.
    
</dd>
</dl>

<dl>
<dd>

**base:** `typing.Optional[str]` — Currency code to use as the base. Case-insensitive. Changing the base needs a paid plan.
    
</dd>
</dl>

<dl>
<dd>

**symbols:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Comma-separated currency codes to return. Leave it out to get all currencies. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_average_rates</a>(...) -> AverageRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the average, minimum and maximum daily rate of each currency between two dates, grouped by month, quarter, year or the whole range. The range can be at most 5 years.

**Available on:** Growth plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment
import datetime

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_average_rates(
    apikey="YOUR_API_KEY",
    start_date=datetime.date.fromisoformat("2026-09-01"),
    end_date=datetime.date.fromisoformat("2026-07-07"),
    base="EUR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `datetime.date` — First day of the range, `YYYY-MM-DD`. Cannot be after today or after `endDate`. The range can be at most 5 years.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.date]` — End of the range, `YYYY-MM-DD`. Defaults to the day before today.
    
</dd>
</dl>

<dl>
<dd>

**base:** `typing.Optional[str]` — Currency code to use as the base. Case-insensitive. Changing the base needs a paid plan.
    
</dd>
</dl>

<dl>
<dd>

**symbols:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Comma-separated currency codes to return. Leave it out to get all currencies. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**period:** `typing.Optional[GetAverageRatesRequestPeriod]` — How to group the days. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">convert_to_ip_currency</a>(...) -> IpToCurrencyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds the country of an IPv4 or IPv6 address and converts an amount from `from` into that country's currency at the latest rate. The target currency comes back in the `to` field.

**Available on:** Growth plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.convert_to_ip_currency(
    apikey="YOUR_API_KEY",
    from_="USD",
    ip="182.186.18.9",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**apikey:** `str` — Your CurrencyFreaks API key, from the dashboard after signing up at https://currencyfreaks.com/signup. Keep it on the server: do not put it in client-side JavaScript.
    
</dd>
</dl>

<dl>
<dd>

**from:** `str` — Currency code to convert from. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**ip:** `typing.Optional[str]` — An IPv4 or IPv6 address. Defaults to the IP address of the caller.
    
</dd>
</dl>

<dl>
<dd>

**amount:** `typing.Optional[float]` — Amount to convert. Must be greater than 0.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_supported_currencies</a>() -> SupportedCurrenciesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every supported currency with its name, country, status, data availability dates and flag icon. Crypto currencies have `countryCode` `Crypto` and metals have `Metal`; both have `countryName` `Global`. No API key needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_supported_currencies()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_currency_symbols</a>() -> CurrencySymbolsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the code and full name of every available currency. No API key needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_currency_symbols()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_historical_data_limits</a>() -> HistoricalDataLimitsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns, for each currency, the first and last date for which rates exist. Use it to check how far back historical, time series and conversion requests can go. No API key needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_historical_data_limits()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.<a href="src/currencyfreaks/client.py">get_open_rates</a>(...) -> OpenRatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Free daily reference rates for about 170 currencies, blended from 127 central banks and official sources. No signup, no API key, open CORS. Rates are JSON numbers. These are daily rates, not intraday.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from currencyfreaks import CurrencyfreaksApi
from currencyfreaks.environment import CurrencyfreaksApiEnvironment
import datetime

client = CurrencyfreaksApi(
    environment=CurrencyfreaksApiEnvironment.PRODUCTION,
)

client.get_open_rates(
    base="EUR",
    date=datetime.date.fromisoformat("2026-01-15"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**base:** `typing.Optional[str]` — Three-letter code of the base currency.
    
</dd>
</dl>

<dl>
<dd>

**date:** `typing.Optional[datetime.date]` — A past date, `YYYY-MM-DD`. Returns the newest published day on or before this date, so a weekend date returns the previous Friday. Defaults to the latest day.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

