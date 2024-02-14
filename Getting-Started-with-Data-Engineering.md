## Languages & Tools

### SQL

- Try out BigQuery (https://console.cloud.google.com/ – has pretty generous free tier)
- Try out Snowflake (https://snowflake.com/ – has 14 day free trial)

### Python

- Go look at how other people do data viz: https://www.kaggle.com/code
- [roadmap.sh > Python](https://roadmap.sh/python): The site roadmaps.sh is an incredible visual learning journey framework (kind of like [scikit-learn's Choose the right estimator](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html)).  I've used this Python one, as well as these: [DevOps](https://roadmap.sh/devops), [AI & Data Scientist](https://roadmap.sh/ai-data-scientist), [MLOps](https://roadmap.sh/mlops), [SQL](https://roadmap.sh/sql), [Software Design & Architecture](https://roadmap.sh/software-design-architecture) 
- Al Sweigart’s books
  - [Automate The Boring Stuff With Python](https://www.automatetheboringstuff.com) - free online book that is an incredible resource for someone brand-new to Python (especially if they're a Windows user)
  - [Beyond The Boring Stuff With Python](https://inventwithpython.com/beyond/chapter0.html) - free online book; this is the "SQL" to Automate The Boring Stuff 🤓 - recommended reading for anyone wanting to learn Object-Oriented Programming in Python, among many more topics.  I treat this like "Python 102"
  - [Python Cookbook](https://www.oreilly.com/library/view/python-cookbook-3rd/9781449357337) - Bunch of worked examples showing how to do more advanced patterns in Python (ever wondered what the `*args, **kwargs` means?)

### Orchestration

To enhance your data engineering and workflow automation skills, consider exploring the following tools, each offering unique features for data pipeline orchestration.  Think of these as tools & frameworks to help you string a bunch of API calls, SQL queries, and Python scripts together in a [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph)

- [dbt (Data Build Tool)](http://www.getdbt.com): dbt enables analytics engineers to transform data in their warehouse more effectively by defining data models, testing data integrity, and documenting processes. Its core functionality allows you to write SQL code to transform your data and then schedule and automate these transformations
- [Airbyte](https://airbyte.com): An open-source data integration platform, Airbyte allows you to consolidate your data from various sources into a single data warehouse. It provides a wide range of pre-built connectors for databases, SaaS applications, and more, facilitating easy and efficient data integration
- [Airflow](https://airflow.apache.org): Developed by Airbnb, Apache Airflow is a platform to programmatically author, schedule, and monitor workflows. Use Airflow to orchestrate complex computational workflows, ensuring each task is executed in the right order and at the right time
  - See [Airflow Ecosystem](https://airflow.apache.org/ecosystem/) for options of hosted Airflow (hint, you're probably not going to want to host it yourself unless you want to go real deep into Software Engineering)
- [Dagster](https://dagster.io): an open-source data orchestrator for machine learning, analytics, and ETL pipelines. It focuses on the development, production, and observation of data workflows, offering a rich development environment and tools for testing and monitoring. Its design philosophy emphasizes code quality, reusability, and the operational aspects of data workflows
- [Prefect](https://prefect.io): Similar to Apache Airflow, Prefect is a newer workflow management system designed for modern infrastructure. It focuses on solving more complex orchestration problems, such as dynamic workflow generation and execution, with an emphasis on ease of use and reliability. Prefect offers both cloud and on-premises solutions to suit different needs

### Data Quality

Maintaining high data quality is crucial for any organization to make accurate decisions and gain insights from their data. Here are tools specifically designed to help you ensure the integrity and reliability of your data:

- dbt (Data Build Tool): As mentioned in the "Orchestration" section, dbt also plays a significant role in data quality. It enables you to test and document your data transformations, ensuring that your data models are reliable and up to standards. dbt's testing capabilities allow you to automatically verify the integrity of your data as part of your transformation workflows.
- [Datafold](https://www.datafold.com): a tool designed to help data teams manage the quality and reliability of their data. It offers features like data diff, which allows you to compare datasets before and after changes, ensuring that code changes do not introduce unexpected data issues. This tool is particularly useful for confirming successful data migrations and understanding the impact of code changes on your data
  - Datafold created a free open source tool, [data-diff](https://www.datafold.com/open-source-data-diff) - great tool for testing changes to tables and for doing before-and-after tests in database migrations (e.g. SQL Server to Snowflake)
- Great Expectations: An open-source data validation framework that allows you to write assertions about your data. It helps data teams eliminate pipeline debt, through data testing, documentation, and profiling. It integrates with modern data stacks and provides a robust suite of features for validating, documenting, and profiling your data to ensure its quality
  - There's a dbt package inspired by it: [dbt-expectations](https://hub.getdbt.com/calogica/dbt_expectations/latest/) - allows dbt users to deploy GE-like tests in their data warehouse directly from dbt, vs having to add another integration with their data warehouse
- [Soda](https://soda.io): An open-source data reliability tool that allows you to monitor, validate, and document your data quality. Soda provides an easy way to write checks on your data in plain SQL or through a Python-based [DSL (Domain-Specific Language)](https://en.wikipedia.org/wiki/Domain-specific_language), offering alerts and insights into your data's health directly within your existing data workflows.

## Other Notes

- [XKCD #1205: Is it worth the time?](https://xkcd.com/1205): As engineers, we tend to want to try new tools and make our own and our teams' lives easier and more efficient. In typical Randall Munroe fashion, this post is a bit tongue-in-cheek, but I've seriously found myself referencing this pretty often for thinking through whether "the juice is worth the squeeze"
- [Atlanta Data Community](https://github.com/bbrewington/atlanta-data-community) – obviously a local resource, but if you're in some other location and want to contribute, I'm glad to rename the repo and make Atlanta a subfolder!  It's on GitHub...[fork & PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) if you want 😁
- The Karen Martin Group has some really great resources on using “Lean” methodologies in an office setting
  - Free Webinars: https://tkmg.com/webinars/
  - Book, “The Outstanding Organization”: https://tkmg.com/books/the-outstanding-organization/  chapter 1 is free to download

## Content to Follow

### Podcasts

- [Monday Morning Data Chat](https://open.spotify.com/show/3Km3lBNzJpc1nOTJUtbtMh?si=c4b6a8263ce34d33)
- [Data Engineering Podcast](https://open.spotify.com/show/2iLvljRGVVIGlJshT5vNDS?si=5ebeeb4ca0154a8c)
- [ML Ops Community Podcast](https://open.spotify.com/show/7wZygk3mUUqBaRbBGB1lgh?si=e665aa993b064a29) 
- [Joe Reis Show](https://open.spotify.com/show/3mcKitYGS4VMG2eHd2PfDN?si=9cc1d3f2ac9f4713)
- [Wharton Moneyball Podcast](https://open.spotify.com/show/7euXqPldw3dB4gX0HP2J5H?si=2e50a50af84744c6)
- [Experiencing Data with Brian T O’Neill](https://open.spotify.com/show/7wVvNYSGGicmX2Nb0XhLl9?si=39eb9a231c164b62)
- [The Changelog: Software Development, Open Source](https://open.spotify.com/show/5bBki72YeKSLUqyD94qsuJ?si=6cdc8a2c48db4c3e)

### YouTube

- Tableau Tim: https://www.youtube.com/@TableauTim 
- SuperDataBrothers: https://www.youtube.com/@superdatabros