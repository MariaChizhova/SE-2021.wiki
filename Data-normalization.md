`normalize(dataframe: pd.DataFrame, scale_type='min max') -> np.ndarray`

Accepts Pandas Dataframe with real values, normalizes by the specified method, returns 'numpy.array`

Methods:
* * min max: returns `(X - X.min()) / (X.max() - X.min())`
* standard: returns `(X - X.mean()) / X.std()`