# Wave ML Cloud Guide

This guide describes how to set up and run Wave ML application on a Cloud.

If you are looking for general information on how to deploy to the cloud, look at the developer guide [here](https://h2oai.github.io/h2o-ai-cloud/docs/userguide/developer-guide).

If you want to utilize H2O-3 in your application, there are no further steps involved. Your application should run the same way on Cloud as locally.

## ENV Variables

For Wave ML to pick up the correct backend technologies it's essential to set up the ENV variables. This is done in your [app.toml](https://h2oai.github.io/h2o-ai-cloud/docs/userguide/developer-guide#apptoml) file.

At first, check if your Cloud has appropriate shared secrets available:

```shell
> h2o secret list
```

You are looking for MLOps Gateway and Steam Address, e.g.:
```shell
h2oai-mlops        	ALL_USERS 	gateway
h2oai-steam        	ALL_USERS 	api
```

Set up your `app.toml` accordingly:

```toml
[[Env]]
Name = "H2O_WAVE_ML_STEAM_ADDRESS"
Secret = "h2oai-steam"
SecretKey = "api"

[[Env]]
Name = "H2O_WAVE_ML_MLOPS_GATEWAY"
Secret = "h2oai-mlops"
SecretKey = "gateway"
```

Now you need to decide whether to use your DAI Steam instance or DAI multinode. Multinode feature is not quite ready yet, but it can be used by:

```toml
[[Env]]
Name = "H2O_WAVE_ML_STEAM_CLUSTER_NAME"
Value = "some-cool-project-multinode-cluster-name"
```

Multinode feature can be used accross the users without worrying of Steam permissions. DAI acts as a resource here and particular instance is ephemeral - it's spinned and destroyed as needed.

The other option is to specify an instance in Steam directly by its name:

```toml
[[Env]]
Name = "H2O_WAVE_ML_STEAM_INSTANCE_NAME"
Value = "my-dai"
```

You can specify the instance name in [build_model()](https://wave.h2o.ai/docs/api/h2o_wave_ml/ml#build_model) function as well:

```python3
model = build_model(_steam_dai_instance_name='my-dai')
```

## Packages
In order to use Steam and MLOps the Wave app needs to include their clients in a requirements file. These packages are not part of a Wave ML installed by `pip`. Take a look for an example [here](https://github.com/h2oai/wave-ml/blob/main/examples/quickstart-cloud-app/requirements.txt).

## Steam SSL Error

The connection to the Steam might not be secured. This depends on the Cloud environment you are connecting to. If you end up with an SSL error include this to ignore it:

```toml
[[Env]]
Name = "H2O_WAVE_ML_STEAM_VERIFY_SSL"
Value = "False"
```

Please checkout the two example applications in GitHub repo [here](https://github.com/h2oai/wave-ml/tree/main/examples/quickstart-cloud-app) and [here](https://github.com/h2oai/wave-ml/tree/main/examples/wine-cloud-app).
