Analyze the webpage on the given URL:

https://web.archive.org/web/20230908091635/https://en.wikipedia.org/wiki/List_of_largest_banks


### Configuration: 

![image](https://github.com/Ga1ou/Data-Engineering-Project/assets/68077417/19d0d5fb-5741-4418-b662-937c328c4f4f)
### HTML:
![image](https://github.com/Ga1ou/Data-Engineering-Project/assets/68077417/28b35cab-eedc-4e95-bdba-fdd507cfb65d)


### Python Code:
```
def extract(url, table_attribs):
    ''' This function aims to extract the required
    information from the website and save it to a data frame. The
    function returns the data frame for further processing. '''
    page = requests.get(url).text
    #print(page[1399:1440])
    soup = BeautifulSoup(page, 'html.parser')
    df = pd.DataFrame(columns=table_attribs)
    tables = soup.find_all('tbody')
    rows = tables[0].find_all('tr')
    
    for row in rows:
        if row.find('td') is not None:
            
            col = row.find_all('td')
            
            bank_name = col[1].find_all('a')[1]['title']
            market_cap = col[2].contents[0][:-1]
            data_dict = {"Name": bank_name, "MC_USD_Billion": float(market_cap)}
            df1 = pd.DataFrame(data_dict, index=[0])
            df = pd.concat([df, df1], ignore_index=True)
            print(col)
    return df

url = "https://web.archive.org/web/20230908091635/https://en.wikipedia.org/wiki/List_of_largest_banks"
table_attribs = {"class": "wikitable"} 
extract(url, table_attribs)
```
Result:


![image](https://github.com/Ga1ou/Data-Engineering-Project/assets/68077417/44f2217c-273d-4056-ae5c-d42998f7d8e9)
