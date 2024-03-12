## Python Code:
```
def load_to_csv(df, output_path):
    ''' This function saves the final data frame as a CSV file in
    the provided path. Function returns nothing.'''
    try:
        df.to_csv(output_path, index=False)
        log_progress(f"Data successfully saved to {output_path}")
    except Exception as e:
        log_progress(f"Failed to save data to {output_path}: {e}")

output_path = '/home/project/output.csv'
#load_to_csv(df_transformed, output_path)
print('Finished output')

```
### Result:


![image](https://github.com/Ga1ou/Data-Engineering-Project/assets/68077417/1bec5052-973c-485f-8308-c7b8b018d8be)

