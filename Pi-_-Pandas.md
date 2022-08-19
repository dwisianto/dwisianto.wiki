# FAQ

## Data frame one by one

- df = pd.DataFrame(columns=('a','b','c'))
- df.loc[df.shape[0]] = ['1','2','3']
- df.shape

## Data frame iteration

- for idx,row in df.iterrows():
-   LOGGER.info(row)
- 