## Languages & Tools

### SQL

**Why You Need It**: SQL is the foundational language for interacting with relational databases, which are the heart of storing and organizing structured data. Data engineers use SQL to query, extract, and manipulate data for various tasks like building pipelines and populating data warehouses.

**Step 1: Learn SQL**
- Start here - [SQL](https://roadmap.sh/sql)
- Free BigQuery training: https://cloud.google.com/blog/topics/training-certifications/free-google-cloud-bigquery-training
- Free Snowflake training: https://www.snowflake.com/en/resources/learn/training/

**Step 2: Try using SQL**:
- [BigQuery](https://console.cloud.google.com/) – has pretty generous free tier and lots of public datasets to query
- [Snowflake](https://snowflake.com/) – has 14 day free trial

### Python

**Why You Need It**: A versatile language widely used in data engineering for data cleaning, transformation, scripting, and automation. Its vast ecosystem of libraries like pandas, NumPy, and scikit-learn simplifies data analysis and manipulation. Also, pytest is an awesome framework for unit testing. You should be doing unit testing.

- Go look at how other people do data viz: https://www.kaggle.com/code & 
- [roadmap.sh > Python](https://roadmap.sh/python): The site roadmaps.sh is an incredible visual learning journey framework (kind of like [scikit-learn's Choose the right estimator](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html))
  - I've used this Python one, as well as these: [DevOps](https://roadmap.sh/devops), [AI & Data Scientist](https://roadmap.sh/ai-data-scientist), [MLOps](https://roadmap.sh/mlops), [SQL](https://roadmap.sh/sql), [Software Design & Architecture](https://roadmap.sh/software-design-architecture) 
- Al Sweigart’s books
  - [Automate The Boring Stuff With Python](https://www.automatetheboringstuff.com) - free online book that is an incredible resource for someone brand-new to Python (especially if they're a Windows user)
  - [Beyond The Boring Stuff With Python](https://inventwithpython.com/beyond/chapter0.html) - free online book; this is the "SQL" to Automate The Boring Stuff 🤓 - recommended reading for anyone wanting to learn Object-Oriented Programming in Python, among many more topics.  I treat this like "Python 102"
  - [Python Cookbook](https://www.oreilly.com/library/view/python-cookbook-3rd/9781449357337) - Bunch of worked examples showing how to do more advanced patterns in Python (ever wondered what the `*args, **kwargs` means?)

### Orchestration

**Why You Need It**: Data pipelines involve multiple steps and data sources. Orchestration tools help visualize, schedule, and automate these workflows, ensuring tasks run in the right order and at the right time - leading to higher trust in the end product. Data Engineering pipelines tend to be ["DAGs" (Directed Acyclic Graph)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) - basically a left-to-right branching flow. Orchestrators manage DAGs to make sure everything runs successfully in order

* [dbt (Data Build Tool)](http://www.getdbt.com): Write & schedule SQL transformations, test data integrity, document processes. Its core functionality allows you to write SQL code to transform your data and then schedule and automate these transformations
* [Airbyte](https://airbyte.com): Consolidate data from various sources into one warehouse with pre-built connectors for databases, SaaS apps, and more
* [Airflow](https://airflow.apache.org): Programmatically author, schedule, & monitor complex workflows
  - See [Airflow Ecosystem](https://airflow.apache.org/ecosystem/) for options of hosted Airflow (hint, you're probably not going to want to host it yourself unless you want to go real deep into Software Engineering)
* [Dagster](https://dagster.io): Open-source orchestrator for ML, analytics & ETL pipelines, prioritizing code quality & reusability.
  - See this "Dagster vs. Others" page for their thoughts on when & why to use it: https://dagster.io/vs
* [Prefect](https://prefect.io): Modern workflow management for complex tasks, emphasizing ease of use & reliability. Has dynamic workflow generation & execution - offers both cloud & on-premise options.

### Data Quality

**Why You Need It**: High-quality data is crucial for accurate insights and decision-making. These tools allow data engineers to define, test, and monitor data quality standards, ensuring data integrity and reliability throughout the pipeline.

- dbt (Data Build Tool): As mentioned in the ["Orchestration"](#Orchestration) section, dbt also plays a significant role in data quality. It enables you to test and document your data transformations, ensuring that your data models are reliable and up to standards. dbt's testing capabilities allow you to automatically verify the integrity of your data as part of your transformation workflows.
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