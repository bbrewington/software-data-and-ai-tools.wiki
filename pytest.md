## Overview & Key Links

The pytest framework makes it easy to write small, readable tests, and can scale to support complex functional testing for applications and libraries

https://docs.pytest.org/

## Why Use It?

As data scientists & data engineers, we need to build an error-free, well-tested, and reliable data pipeline that does not break in production.  That's REALLY hard to do & maintain without automated testing

(these points taken from [guru99.com > pytest-tutorial](https://www.guru99.com/pytest-tutorial.html))

- Very easy to start with because of its simple and easy syntax.
- Can run tests in parallel.
- Can run a specific test or a subset of tests
- Automatically detect tests
- Skip tests
- Open source

## Examples & Tutorial Notes

- [Pytest for dbt macros](https://pytest-dbt-core.readthedocs.io/en/latest/)
- [Quick & Dirty Pytest Cookbook (by Felipe Zapata)](https://blog.esciencecenter.nl/a-quick-and-dirty-pytest-cookbook-58051a2980c3)
- [pytest-docker-compose](https://pypi.org/project/pytest-docker-compose/): manages containers used in integration tests
- [conveyordata/data-product-portal —> backend tests with pytest](https://github.com/conveyordata/data-product-portal/tree/main/backend/tests)
- [pytest-eucalyptus](https://pypi.org/project/pytest-eucalyptus/): BDD plugin for pytest (parses Gherkin statements into test cases)
- PyData talk: [Unit Testing for Data Scientists (Hanna Torrence)](https://www.youtube.com/watch?v=Da-FL_1i6ps)
  - [01:10](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=70s) Outline of testing
  - [02:05](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=125s) Benefits of unit Testing
  - [03:20](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=200s) Why people do not write unit test
  - [05:25](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=325s) Data Science Theory workflow and practice
  - [09:05](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=545s) Pytest Framework with example
  - [12:10](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=730s) Pytest Fixtures
  - [16:15](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=975s) Built-in Fixtures
  - [18:10](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=1090s) Flexibility of Fixture
  - [22:15](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=1335s) Mocks
  - [29:15](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=1755s) Mock returns
  - [33:50](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=2030s) Mock asserts
  - [38:00](https://www.youtube.com/watch?v=Da-FL_1i6ps&t=2280s) Running over due to time constraints