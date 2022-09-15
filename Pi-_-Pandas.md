



# FAQ

## Init

```
import pandas as pd

data = {
  "calories": [420, 380, 390],
  "duration": [50, 40, 45]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df) 
```

## Data frame one by one

- df = pd.DataFrame(columns=('a','b','c'))
- df.loc[df.shape[0]] = ['1','2','3']
- df.shape

## Data frame iteration

- for idx,row in df.iterrows():
-   LOGGER.info(row)
- 