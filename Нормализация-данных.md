`normalize(dataframe: pd.DataFrame, scale_type='minmax') -> np.ndarray`

Принимает Pandas Dataframe с вещественными значениями, нормализует указанным методом, возвращает `numpy.array`

Методы: 
* minmax: возвращает `(X - X.min()) / (X.max() - X.min())`
* standard: возвращает `(X - X.mean()) / X.std()`
