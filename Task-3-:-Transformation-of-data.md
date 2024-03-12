```
def transform(df, csv_path):
    """
    This function accesses the CSV file for exchange rate information, and adds three columns to the dataframe, each
    containing the transformed version of Market Cap column to respective currencies.
    """
    exchange_rate = pd.read_csv(csv_path)
    exchange_rate = exchange_rate.set_index('Currency').to_dict()['Rate']
    df['MC_GBP_Billion'] = [np.round(x*exchange_rate['GBP'], 2) for x in df['MC_USD_Billion']]
    df['MC_EUR_Billion'] = [np.round(x*exchange_rate['EUR'], 2) for x in df['MC_USD_Billion']]
    df['MC_INR_Billion'] = [np.round(x*exchange_rate['INR'], 2) for x in df['MC_USD_Billion']]
    return df

```

Result:


![image](https://github.com/Ga1ou/Data-Engineering-Project/assets/68077417/c374daf7-0807-425c-8162-497e46efeb84)
