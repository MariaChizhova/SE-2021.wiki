Using the URL, you can get statistics similar to the results of calling the `statistics' function (see above)

`/statistics/mean_age/{col}/{target}`

`/statistics/mean_age_num/hypertension/{target}`

`/statistics/stroke/{col}/{target}/{opposite_target}`

For example, if your server is running at `http://127.0.0.1:8000`:

`http://127.0.0.1:8000/statistics/mean_age/ever_married/Yes`