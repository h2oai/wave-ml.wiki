# Wave ML Roadmap

The roadmap page lists topics both scheduled to be implemented and/or explored. Some of the topics are ongoing.

## v0.8.0 (June 2021)
- [x] Add an option to download autodoc.

## v0.7.0 (May 2021)
- [x] Make Steam utility functions and an option to specify the instance in runtime.
- [x] Train, test and validate the model using `Pandas.DataFrame`.

## v0.6.0 (May 2021)
- [x] Incorporate a validation dataset option for the model building process.
- [x] Support choosing of columns for categories, features and dropping for the model building process.

## v0.5.0 (April 2021)
- [x] Provide hyper-parameters for the model building.

## v0.4.0 (March 2021 - April 2021)
- [x] Integrate *H2O DriverlessAI* client with current codebase. Unify the API and make *DAI* usable locally if available.
- [x] Support *H2O Steam*, if available, to instantiate *DAI*. We should be able to spin both plane and multinode instances.
- [x] Integrate *OpenID* with *WaveML* so *DAI* can be used both with user/password and token approach.
- [x] Provide a way to *deploy* a model and *predict* on the deployed model.
- [x] Move API from GitHub frontpage to a more appropriate place.

# Topics

## Core functionality
- [ ] Explore the possibilities to spin *H2O-3* on *H2O Steam*.
- [x] Explore the model deployment process using *MLOps*.
- [ ] Look at the *MOJO* and *Python scoring pipeline* as the alternative way of loading a model into *Wave ML*.
- [ ] Provide a way to pass a DAI/H2O-3 client for the user.
- [ ] Explore the advantages of having a regular Wave component able to handle building and deploying a model.

## ML oriented functionality
- [x] Explore the advantages of automatic data typing for the rest of the columns (other than a target column).
- [ ] Make other dataframes working with Wave ML - `H2OFrame` and `datatable`.
- [ ] Provide a way to *explain* a model. (Might be not possible from MLOps yet).
- [ ] Create a program able to generate a template Wave App based on a given dataset. Useful to quickly start a predictive app.

## CI/CD
- [ ] Set up automatic testing to test Steam->DAI->MLOps integration.

## Documentation
- [x] Add more examples to the repository. We need both decision-support and ML-oriented examples.
- [ ] Create a chart with decision processes being made inside *WaveML*. It should be clear what resource will be used in the background based on *ENV* variables.
- [x] Create an architecture diagram also showing the *OIDC* flow.
- [x] FAQ section in Wiki.
