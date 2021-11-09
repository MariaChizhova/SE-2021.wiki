`linear_regression(X: np.ndarray, y: np.ndarray, return_value: str = None)`

Solves the linear regression problem. Depending on 'return_value' returns:
* coef: regression coefficients
* intercept: free regression member
* None: an object from which you can call `score(X, y)` and get R^2 score predictions