# Quick Start Guide

This guide shows how to quickly start with Wave and Wave ML.

First off, set up a directory and install Wave, Wave ML, and other dependencies using pip. Virtual env is not mandatory here but a good practice:

```shell
> mkdir quickstart
> cd quickstart/
> python3 -m venv venv 
> ./venv/bin/pip install h2o-wave[ml] datatable sklearn
```

Download or copy a [`quickstart.py`](https://github.com/h2oai/wave-ml/blob/main/examples/quickstart.py) and [dataset](https://github.com/h2oai/wave-ml/blob/main/examples/quickstart-cloud-app/titanic.csv) from repository. E.g.:

```shell
> wget https://raw.githubusercontent.com/h2oai/wave-ml/main/examples/quickstart.py
> wget https://raw.githubusercontent.com/h2oai/wave-ml/main/examples/quickstart-cloud-app/titanic.csv
```

Run Wave in another terminal window as described [here](https://wave.h2o.ai/docs/tutorial-hello#step-1-start-the-wave-server) and run the app:

```shell
> ./venv/bin/wave run quickstart
```

Wait until the model is complete and head your browser to http://localhost:10101/demo. You should see a simple application:

<kbd><img src="assets/cm.gif" alt="confusion matrix"></kbd>

You can find more useful info in [this blog](https://wave.h2o.ai/blog/ml-release-0.3.0).
