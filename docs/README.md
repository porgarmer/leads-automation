The Leads Automation System, as the name suggests, automates the process of generating leads. It uses Goodreads as the source for getting authors and Veripages to get those authors’ contact information. The system is a four-step process. There’s the Goodreads crawler, the age and address filler, and Veripages scraper where we get the author’s contact number and email, and the exporter that exports those authors into leads. 

For context, I built this system for my intership and the company's target market are authors.

I chose Goodreads as my data source because they have a lot of data, and their site structure is consistent. For the how to get the author's contact, I used Veripages because it is what the company uses, and it is also the only site that doesn't require a login. 

Below is the process flow for the pipeline:


Goodreads crawler flow

![alt text](image.png)

This is the high level flow for the Goodreads crawler. The crawler will extract book titles, their rating, URL, the author, the authors bio or about author, and date of birth and death if provided. The crawler will then check if the author’s name already exists in the company leads database. If it does, it will drop that author. It will then check if the author already exists in the system’s database so there won’t be duplicates. If it does, it will also drop that author. After the author passes those checks, that crawler will proceed on cleaning the data, then saving that author into the system’s db. The crawler will then check if the number of scraped authors is already greater than or equal to the limit (which is set in the .env file. I’ll be showing that later). If it is, it will stop the crawl. 


Author age and address filler flow 

![alt text](image-1.png)

The age and address filler will fill the author’s age and address. This done so in order for the system to determine which result from Veripages is the best candidate to be the author’s actual information. The age and address filler will fetch authors from the system database whose ages and addresses have not been filled yet. It will check if the author’s date of birth exists, if it does it calculates it. It if doesn’t, it just sets it to none. After that, it will extract the author’s address and candidate addresses. It will repeat this until there’s no more authors left to process.


Veripages scraper flow 

![alt text](image-2.png)

The Veripages scraper will fill in the author’s contact number and email. It fill fetch the authors that have their  age and addresses filled, then search for an author’s name in Veripages. It then extracts the first 10 results, and selects the result that’s the best candidate to be the author’s actual information. It does this by comparing the age and address the author has in record in the system’s database to the one in the Veripages search result. If there’s no best candidate, the scraper will default to selecting the first result. After selecting a result, it will then extract the contact number and email. If the contact number is not provided, the author will be dropped. If the contact number is provided, the scraper will proceed to update the author’s record in the database and fill their contact number and email if provided. It will repeat these until there’s no more authors to process. 


Exporter flow

![alt text](image-3.png)

The exporter will export the unexported authors into an Excel file. It will fetch those unexported authors, checks again if any of the authors already exists in the company’s leads database. Authors that already exists will not be included. The exported file can be located in the exports folder. 
