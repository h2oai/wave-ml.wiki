This is a snippet from: https://github.com/h2oai/wave/pull/373

### Datatable

`Datatable` is used to transform the prediction output from an H2O-3 [here](https://github.com/h2oai/wave/blob/f43d5bd202f7b248064b81e23af3890d14fd03a2/py/h2o_wave/ml.py#L183). The reason for this is to provide the same output interface both for H2O-3 and DAI having both saving the predictions on disk. H2O-3 has also another ways to obtain predictions and those are:
- Using Python object. This produces string values and we would end up with retyping directly in Python.
- Using `pandas` object. That introduces a new package.

`Datatable` seems like a good option considering DAI is saving predictions onto disk.

Another thing to mention; this is needed because predictions are made on instance. In case of a future `deploy_model()` the predictions will AFAIK be row based. But I think it's good to support both batch and row (instance vs deployed).

### Storing models

Saving and loading of a model is available in `ML API`. This functionality is temporary however as `save_model()` will became `deploy_model()` later, once we have a functional infrastructure in place with `H2O-3` support. The goal was to provide a way to store and load model for `H2O-3` instance.

Since the models are stored as binary models, the downside is also the incompatibility between the `H2O` versions.

### H2O-3 instance

`ML API` spawns own instance of `H2O-3` unless the `H2O_WAVE_H2O3_URL` ENV variable is specified. If specified, the running instance will be used. e.g.:

```bash
 H2O_WAVE_H2O3_URL=http://192.168.1.6:54321/ python3 examples/ml_ex.py
```

### Automatic conversion

The target column is checked for a type and changed appropriately using [this function](https://github.com/h2oai/wave/blob/f43d5bd202f7b248064b81e23af3890d14fd03a2/py/h2o_wave/ml.py#L116). The conversion to a categorical type is made for all `str` types and `int` types if unique values for a column is below `INT_TO_CAT_THRESHOLD` (set to 50).

For the future release the separate attribute setting *classification* vs *regression* might be a required addition (considering DAI).