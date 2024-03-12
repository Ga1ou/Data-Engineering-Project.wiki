'''
def run_query(query_statement, sql_connection):
    This function runs the query on the database table and
    prints the output on the terminal. Function returns nothing. 
  
    
    query_output = pd.read_sql(query_statement,  sql_connection)
    print(query_statement)
    print(query_output)


query_statement = f"SELECT * FROM Largest_banks"
run_query(query_statement, conn)

'''

### Output:


![image](https://github.com/Ga1ou/Data-Engineering-Project/assets/68077417/dc6ca0d4-dbd7-4f25-a614-7aecd3087721)
