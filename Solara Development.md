## Solara Development


After checking out the repository, run the following command to install the necessary dependencies:

```bash
bundle exec install
```

To run Solara on your local machine, clone the example project from [Infinite](https://github.com/Solara-Kit/Infinite).
Ensure that both Solara and Infinite reside in the same root folder. Then, execute:

```bash
bundle install
```

This will set up everything you need to get started.

> For complete details, please refer to the Infinite repository. [Infinite](https://github.com/Solara-Kit/Infinite).

# Testing

[**RSpec**](https://rspec.info/) is utilized for testing Solara, encompassing two main types of testing outlined below:

### Unit Testing

Unit testing focuses on verifying the behavior of individual functions within a single class. For example, `solara/lib/solara_cli_spec.rb` tests the functionality of each method in the `CLI` class.

### Integration Testing

Integration testing evaluates the runtime behavior of the entire gem. The `TestLab` repository ([GitHub - TestLab](https://github.com/Solara-Kit/TestLab)) contains the projects necessary for running these tests. The tests are executed within a cloned environment. For specific implementation details, refer to [solara_manager_integration_spec.rb](https://github.com/Solara-Kit/Solara/blob/main/solara/lib/spec/solara_manager_integration_spec.rb).
