##  1. /ETFSector/
### Definition: 
   * Users can get ETF sector exposure data. Data includes two parts: exposure rate and industry.
   * The API I used is [ETFs Sector Exposure](https://finnhub.io/docs/api/etfs-sector-exposure).
### Query Parameters:
   * ETF symbol: A valid ETF symbol. (Ex: SPY, VO)
<details>
<summary>Example Usage:</summary>
<img width="494" alt="Screen Shot 2021-06-13 at 03 17 44" src="https://user-images.githubusercontent.com/56367024/121791745-f43d0d80-cbf5-11eb-8fe0-8376f2e31630.png">
</details>

<details>
<summary>Example Return:</summary>


exposure:26.55 -- industry: Information Technology  
exposure:12.99 -- industry: Health Care  
exposure:12.35 -- industry: Consumer Discretionary  
exposure:9.97 -- industry: Financials  
exposure:9.07 -- industry: Communication Services  
exposure:8.91 -- industry: Industrials  
exposure:6.18 -- industry: Consumer Staples  
exposure:2.83 -- industry: Energy  
exposure:2.71 -- industry: Materials  
exposure:2.65 -- industry: Utilities  


##  2. /CryptoAPI/
### Definition: 
   * Users can get crypto parity data, and see graphical data.
   * The API I used is [Cry]().
### Query Parameters:
   * It was just a dream, just a dream..
<details>
<summary>Example Usage:</summary>

## 3. /commodities/
### Definition: 
   * One of the financial APIs about commodities
   * The API I used is [Quandl](`https://www.quandl.com/api/v3/datasets/{DATABASE_CODE}/{DATA_CODE}{MONTH}{YEAR}?api_key={QUANDL_API_KEY}`).

### Query Parameters:
   * JSON body with data code keyed as code, start year as start and end year (Ex: B
 * **Used API** `https://www.quandl.com/api/v3/datasets/{DATABASE_CODE}/{DATA_CODE}{MONTH}{YEAR}?api_key={QUANDL_API_KEY}` [documentation]((https://www.quandl.com/data/DCE-Dalian-Commodities-Exchange/usage)
