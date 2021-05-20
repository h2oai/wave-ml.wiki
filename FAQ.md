# F.A.Q.

### What is Wave ML?
[Wave ML](https://wave.h2o.ai/docs/wave-ml) is a [package](https://pypi.org/project/h2o-wave-ml/), a library that can be installed along [H2O Wave](https://wave.h2o.ai/). It provides high level [API](https://wave.h2o.ai/docs/api/h2o_wave_ml/index) for training, deploying and scoring machine learning models. It utilizes H2O-3 AutoML or DAI behind the scenes.

### What is the goal of Wave ML?
To simplify machine learning tasks. Provide the [API](https://wave.h2o.ai/docs/api/h2o_wave_ml/index) runnable both locally and on [Hybrid Cloud](https://h2oai.github.io/h2o-ai-cloud/). Utilize whatever H2O technologies are available under the hood. You might be able to run the same code locally or on the Cloud using the H2O stack automatically.

### Who is Wave ML for?
Wave ML has simple [API](https://wave.h2o.ai/docs/api/h2o_wave_ml/index) and hides a lot of complexity under the hood. If you don't want to tackle with Steam, MLOps or DAI, Wave ML can do it for you.

### What is the difference between Wave and Wave ML?
[Wave](https://wave.h2o.ai/docs/getting-started#what-is-h2o-wave) is a software stack for building browser-based applications. [Wave ML](https://wave.h2o.ai/docs/wave-ml) is a companion package extending the possibilities of Wave by providing the high level [API](https://wave.h2o.ai/docs/api/h2o_wave_ml/index).

### Can I create a UI with Wave ML?
No. Wave ML is purely an [API](https://wave.h2o.ai/docs/api/h2o_wave_ml/index) extension and does not provide any components or other graphical parts.

### Why would I use Wave ML instead of H2O-3 AutoML?
The same app written using Wave ML should be runnable on cloud providing e.g. provisioned H2O-3 instance or DAI.
You are not obligated to use it, however. You can freely use H2O-3 in Wave if it's a better fit.

### Can Wave-ML become a replacement of the DAI Python client or H2O-3 client altogether?
It's not a goal for Wave ML to be a 100% replacement for DAI and H2O-3 clients. The **ideal** end goal, however, would be to unify whatever is possible for those two clients.

### Are there plans to support Pandas.DataFrame or H2OFrame?
Yes. Pandas is already supported and there are plans to support even *datatable*. It's in [[Roadmap]].

### Are there plans to support sklearn models in the future?
No.

### Can I make my models reproducible?
It's possible. Wave ML supports reproducibility the same way DAI does and H2O-3 does. You can pass additional *kwargs* arguments to enable it.

### Can you send custom params to H2O AutoML or DAI?
Yes you can through *kwargs*. Look at the [API](https://wave.h2o.ai/docs/api/h2o_wave_ml/index).

### Is there a plan to support model inspection?
Yes it is. There are some constraints currently not allowing us to do it for DAI models. It's in [[Roadmap]].

### Would you consider allowing the user to interact with a model using the existing H2O-3 and/or DAI python interface?
This is possible for an H2O-3 backend based [Model](https://wave.h2o.ai/docs/api/h2o_wave_ml/ml#model). It's not possible for a DAI model as this ends up being a deployed MLOps model in a final stage. This topic is in a [[Roadmap]] and might be reconsidered. 
