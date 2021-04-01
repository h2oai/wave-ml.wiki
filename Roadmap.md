# Wave ML Roadmap

The roadmap page lists topics both scheduled to be implemented and/or explored. Some of the topics are on-going.

## v0.4.0 (April 2021)
- [ ] Integrate *H2O DriverlessAI* client with current codebase. Unify the API and make *DAI* usable locally if available.
- [ ] Support *H2O Steam*, if available, to instantiate *DAI*. We should be able to spin both plane and multinode instances.
- [ ] Integrate *OpenID* with *WaveML* so *DAI* can be used both with user/password and token approach.
- [ ] Provide a way to *deploy* a model and *predict* on the deployed model.

# Topics

## Core functionality
- [ ] Explore the possibilities to spin *H2O-3* on *H2O Steam*.
- [ ] Explore the model deployment process using *MLOps*.
- [ ] Look at the *MOJO* and *Python scoring pipeline* as the alternative way of loading a model into *Wave ML*.
- [ ] Create a program able to generate a template Wave App based on a given dataset. Useful to quickly start a predictive app.
- [ ] Train model from `Pandas.DataFrame` and `H2OFrame`.
- [ ] Explore the advantages of automatic data typing for the rest of the columns (other than a target column).

## API
- [ ] Provide a way to *explain* a model.

## CI/CD
- [ ] Set up automatic testing to test Steam->DAI->MLOps integration.

## Documentation
- [ ] Move API from GitHub frontpage to a more appropriate place. We might use another repository to carry *Wave* and *Wave ML* docs together.
- [ ] Add more examples to the repository. We need both decision-support and ML-oriented examples.
- [ ] Create a chart with decision processes being made inside *WaveML*. It should be clear what resource will be used in the background based on *ENV* variables.