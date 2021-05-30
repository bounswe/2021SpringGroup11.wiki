# Meeting 9.2

## Meeting Information 

### Date : 2021-05-30 13.30-14:40 (GMT+3)
### Platform : MS Teams

## Participants 

- [x] Alper Canberk Balcı
- [x] Bekir Tatar
- [ ] Egemen Kaplan
- [x] Emin Deniz
- [x] Eren Altunoğlu
- [ ] Fikri Cem Yılmaz
- [ ] Hatice Şule Erkul
- [x] Mehmet Yasin Şeremet
- [x] Selman Berk Özkurt

## Issues

* Deciding the project architecture

## Decisions

### Functional Decisions

 * We are making a financial information project.
 
#### Structure of partial projects

There are going to be two Django processes. One will retrieve data from the source and put in the database, the other will provide our API.
There is going to be another process (React) which will provide a front end.

 * **Information Retrieval:** *(Django Process 1)* Get data using RESTful API from one of the sources described below. Everyone will select one of the candidate subjects described. New data should be obtained at regular intervals.
 * **Database Building:** *(Django Process 1)* All the information obtained from the source should be put in a local PostgreSQL database. This should ideally have columns for all the data obtained from the source.
 * **RESTful API:** *(Django Process 2)* Any request from the user will be returned as a big JSON file. This may encompass past financial data at regular intervals. This should basically be a *time series* structure. The arguments should be first time, last time and interval (day, week, minute etc.). If OHLC(Open High Low Closed) is to used(ideal case), SQL queries can generate OHLC for given interval.
 * **Front End:** *(React Process)* The front end shall make a API request and send it to Django Process 2. Then it should form the returned time series JSON into a chart using [Plotly Candlesticks](https://plotly.com/javascript/candlestick-charts/) or similar.

#### Candidate Data and Sources

 * Any cryptocurrency market data from [Binance](https://binance-docs.github.io/apidocs/spot/en/#market-data-endpoints) , [Coingecko](https://api.coingecko.com/api/v3/simple/price?ids=ethereum,ripple,bitcoin,litecoin,monero,zcash&vs_currencies=usd,eur,gbp,try) or any other source.
 * Any Foreign Exchange rate from FXCM , Yahoo Finance, Tradingview or any other source. [Fixer (easy, limited)](https://fixer.io/product).
 * Any stock rates (BIST,NASDAQ,NYSE etc).
 * Any commodity prices (Gold, Oil, Iron etc.).
 * Macroeconomic data (eg. CPI, Unemployment, Real Exchange Rate, ) from [FRED](https://fred.stlouisfed.org/docs/api/fred/series.html) or [World Bank](http://databank.worldbank.org/) ([alternative link](http://data.worldbank.org/)) or any other source.

*Notice:* [Finnhub](https://finnhub.io/) is good for virtually all of them


### Non-Functional Decisions

 * Dockerizing the files before or after the implementation of codes is discussed, not decided on.
 * Everyone will be making their independent implementations till next Sunday (June 6'th) and we will dockerize them, review each others' code and prepare the deliverables in the remaining time.
 * We will use the templates prepared by Bekir in the github repository.


## Achievements 

 * We fixed the project architecture, functionality and organization.

## Assignments

 * Ask the opinion of the Customer about these decisions above. Also ask whether it is OK for everyone to write for the same category (eg. Cryptocurrency). **Fikri**
  * We may want to have the customer in our meeting tuesday night.
 * Everyone should have working API giving graphical output and filling a local database, until next Sunday (June 6'th).
 * Everyone must determine the exact information type they will implement until the meeting on Tuesday.

## Next Meeting Info

### Date : 2021-06-01 21:00-22:00 (GMT+3)

### Platform : MS Teams
