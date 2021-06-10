
# Milestone 2 Deliverables


 [**Link to V.0.1 Release Tag** ](https://github.com/bounswe/2021SpringGroup11/releases/tag/v.0.1)

## Members Involved

 * Fikri Cem Yılmaz
 * Bekir Tatar
 * Mehmet Yasin Şeremet
 * Eren Altunoğlu
 * Muhammed Emin Deniz
 * Selman Berk Özkurt
 
 
 # Applications
 
 Most of the applications are concerned with similar financial information providing uses. These applications intend to accumulate information from a source with limited use and store the information in the database. Then we can request data from our system whenever we need. 
 
 Each of these applications work with some other data stream and relevant API from [Finnhub](https://finnhub.io/).
 
 *Disclaimer:* We do not advertise or foresee any use for this application besides personal educational use with one's own API key from Finnhub.
 
 
 
 ## FXrates
 **Selman Berk Özkurt**
 
This is one of the financial applications described above. 


 ### Functionalities
 
 #### Offered 
 
 * **Application Graphical User Interface:** `/FXrates/index.html`
 * **Application POST API (For Comments):** `/FXrates/postcomment.html`
 * **Application GET API (For Prices):** `/FXrates/[pairID]/[dataFrequencyInMinutes]/[startPOSIXtime]/[endPOSIXtime].json`
 
 
 #### Used
 
 * **Forex Candles from Finnhub:** `https://finnhub.io/api/v1/forex/candle` [documentation](https://finnhub.io/docs/api/forex-candles)
 
 ### Usage Guide
 
 One use case is to fill the local database from financial information source. It can be done regularly according to the needs of the server operator. To get the relevant data for last `[hours]` hours:
 
 `python manage.py update [hours]`
 
should be called.


 #### API Use
 
 The GUI can be used to make requests using html forms and display the results. These include posting comments and getting market data.
 
 **Get Price API:** Get request to the URI with arguments in the format `/FXrates/[pairID]/[dataFrequencyInMinutes]/[startPOSIXtime]/[endPOSIXtime].json` returns market data in JSON format. Example: `http://127.0.0.1:8000/FXrates/api/USD_TRY/15/1622579760/1622925360.json`
 
 **Post Comment API:** A Post request to `FXrates/postcomment.html` with JSON body of key-value pairs keyed `name` for user name, `pair` for the relevant currency pair and `message` for the comment body. 
 
 In all cases pair must be one of `EUR_USD`, `GBP_USD`, `USD_JPY`, `USD_TRY`.
 
 
 ## Spam
 **Muhammed Emin Deniz**
 
*Short Description*
Identify the spam email and keep them in a list 

 ### Functionalities
 check an email
see all emails that you searched before
 
 #### Offered 
 
 * **Application Graphical User Interface:** `/spam/`
 * **Get Query List [GET]** `/spam/getList/`
 * **Query new email [POST]** `/spam/addItem/`
 * **Delete History Item [POST]** `/spam/deleteItem/<int:item_id>/`

 #### Used
 
 * **Used API** `https://api.eva.pingutil.com/email?email=test@mail7.io` [documentation](https://eva.pingutil.com/)
 
Usage Guide
`https://api.eva.pingutil.com/email?email=test@mail7.io`
  
 *GUI Use*
![image](https://user-images.githubusercontent.com/44745432/121440893-7678c800-c991-11eb-9b8a-037c8509ab1f.png)
 
 
  ## stocks
 **Bekir Tatar**
 
*Short Description*
	
	It is a financial app that displays some stock prices.

 ### Functionalities
 
 #### Offered 
 
 * **Application Graphical User Interface:** `stocks/home`
 * **Application GET API (get current stock prices)** `stocks`
 * **Application GET API (get stock prices in some time period)** `stocks/[symbol]/[resolution]/[from]/[to]`
 * **Application GET API (get comments for specific stock)** `stocks/comments`
 * **Application POST API (post comments for specific stock)** `stocks/comments/[symbol]`


 #### Used
 
  * **Stocks quote from Finnhub:** `https://finnhub.io/docs/api/quote` [documentation](https://finnhub.io/docs/api/quote)
	* **Stocks Candles from Finnhub:** `https://finnhub.io/docs/api/stock-candles` [documentation](https://finnhub.io/docs/api/stock-candles)
 
 ### Usage Guide
 	Before the run server, 'python manage.py initiliaze 90' command should be called for configure the database with initial values.
*Environment variables etc.*

 #### API Use
 	
  In the front page, Stock symbol,resolution and and the dates could be selected to display prices as candle chart.
 
 
 
 
 
  ## ETFsector
 **Mehmet Yasin Şeremet**
 
*Short Description*

 ### Functionalities
 
 By entering a valid ETF symbol to the webpage, you can see the industries and exposure levels. This functionality uses GET. In addition, your mail address is saved in order to subscribe this data. This mail addresses is saved in DB by using POST. 
 
 #### Offered 
 
 * **Application Graphical User Interface:** `ETFSector/ETFSector.html`
 
 #### Used
 
 * **Used API** `https://finnhub.io/api/v1/etf/` [documentation](https://finnhub.io/docs/api/etfs-sector-exposure)
 
 ### Usage Guide
 
 There is no need for additional info.
 
 #### API Use
 
  GUI could be used as enter the symbol, make request to the API, show the results in the html. After entering an email address, you will be directed to another http request showing that you are successful.

 
 
 
  ## logosearch
 **Fikri Cem Yılmaz**
 
*Short Description*
This is a Logo Search Page, where you can customize with adding new logos for specific keys or urls. In the main page ("/logosearch") you can search for any logo, if you cannot find or if you want to change, then you can suggest a new logo for any URL you want. In suggestion page ("/logosearch/suggest") you should provide link for both site and image. Don't forget that site only accepts jpg,png and jpeg format.
I had already explained on my app's readme page so I don't want to mess here you can check the readme file for functionality explanations and visual examples.

https://github.com/bounswe/2021SpringGroup11/blob/master/practice-app/logosearch/README.md
 
 
 
 
  ## commodities
 **Eren Altunoğlu**
 
One of the financial APIs about commodities

 ### Functionalities
 
 #### Offered 
 
 
 * **Application Graphical User Interface:** `/commodities`
 * **Application POST API (For Commodities): ** `/commodities/data`*
 
 #### Used
 
 * **Used API** `https://www.quandl.com/api/v3/datasets/{DATABASE_CODE}/{DATA_CODE}{MONTH}{YEAR}?api_key={QUANDL_API_KEY}` [documentation]((https://www.quandl.com/data/DCE-Dalian-Commodities-Exchange/usage)
 
 ### Usage Guide
 
QUANDL_API_KEY Must be set.

 #### API Use
 
 **Get Commodities API** *A get request to `/commodities`*
 
 **POST Commodity Data API** *A post request to 'commodities/data' with JSON body with data code keyed as code, start year as start and end year*
 

 
 # Effort Table
 
 
 | Member | Effort |

| --- | --- |

|  Selman Berk Özkurt |  Initiated the finance application bundle. Prepared the working templates for the front end and the Django server. Involved in the overall architecture for the finance bundle. |

|  Fikri Cem Yılmaz |  First, I've find myself an public api to use in this project. Then I've decided logo api grants me flexibility to use both get and post methods. After researching how to work with postgres and django, I've started communicate with public api, then I've grant new inputs to database. Then I've implemented test cases. After finishing my part I've reviewed my other team mates pull requests, then tried to upload the docker image to AWS but cannot succed it.|

|  Mehmet Yasin Şeremet | Initially, I decided on which functionality according to our previous decision I implement in this practice app. Then, I reseached about the finance APIs I can use. After this process, I decided to implement the ETF exposure part using a related finnhub.io API. In addition, I reviewed code of some team members.

| Eren Altunoğlu | First of all, I researched on APIs about commodity. I found two different APIs  https://api.commoprices.com/ and https://www.quandl.com/tools/api. I used the latter one. I used Dalian Commodities Exchange (https://www.quandl.com/data/DCE-Dalian-Commodities-Exchange/documentation) dataset. I tested the api and there was many ‘None’ data. APIs having consistent data was premium. So, I decided to not save the data. Showing data in candlestick chart was challenging because I did not use jQuery. I researched on candlestick charts, and I found that https://canvasjs.com/javascript-stockcharts/stockchart-date-time-axis. I did not want to use jQuery because it will make using django meaningless. So, I made API call in django view. I found a trick at https://stackoverflow.com/questions/21626048/unable-to-pass-jinja2-variables-into-javascript-snippet/21628553. Therefore, I was able to use the data from the django view in JavaScript of html template. Finally, I tested my app, created merge request and reviewed other people's code. |

| Bekir Tatar | Made some research about Django and Django REST Framework. Studied Docker. Implemented the Stocks API using Django REST framework. Reviewed some team members applications. |

 