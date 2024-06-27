## 📘 Intro

Welcome to the "Getting Started in Data Engineering" wiki! This guide is designed to equip aspiring data engineers with the knowledge and tools they need to get started in this exciting field. Whether you're a complete beginner or looking to brush up on your skills, this wiki will provide you with a solid foundation.

And if you haven't read it yet, I'd start with Joe Reis & Matt Housley's book [Fundamentals of Data Engineering](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/).  That one tends to create lightbulb moments to see how everything fits together

> [!TIP]
> Just a shameless plug, by the way: If any of this piques your interest, or if you're looking for outside help on this topic, then head over to [Aimpoint Digital's Data Engineering & Infrastructure](https://www.aimpointdigital.com/services/data-engineering-infrastructure) page. Drop us a line! We'd love to help guide you in your data engineering journey!

## 🛠️ Languages & Tools

### 💾 SQL

**Why You Need It**: SQL is the foundational language for interacting with relational databases, which are the heart of storing and organizing structured data. Data engineers use SQL to query, extract, and manipulate data for various tasks like building pipelines and populating data warehouses

**Step 1: Learn SQL**
- Start here - [roadmap.sh > SQL](https://roadmap.sh/sql)
- Free BigQuery training: https://cloud.google.com/blog/topics/training-certifications/free-google-cloud-bigquery-training
- Free Snowflake training: https://www.snowflake.com/en/resources/learn/training/
- Free Databricks training: https://www.databricks.com/resources/webinar/learn-databricks-sql-from-the-experts

**Step 2: Try using SQL**:
- [BigQuery](https://console.cloud.google.com/) – has pretty generous free tier and lots of public datasets to query
- [Snowflake](https://snowflake.com/) – has 14 day free trial
- [Databricks](https://www.databricks.com/try-databricks) - has 14 day free trial

### 🐍 Python

**Why You Need It**: A versatile language widely used in data engineering for data cleaning, transformation, scripting, and automation. Its vast ecosystem of libraries like pandas, NumPy, and scikit-learn simplifies data analysis and manipulation. Also, pytest is an awesome framework for unit testing. You should be doing unit testing

- [roadmap.sh > Python](https://roadmap.sh/python): The site roadmaps.sh is an incredible visual learning journey framework (kind of like [scikit-learn's Choose the right estimator](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html))
  - I've used this Python one, as well as these: [DevOps](https://roadmap.sh/devops), [AI & Data Scientist](https://roadmap.sh/ai-data-scientist), [MLOps](https://roadmap.sh/mlops), [SQL](https://roadmap.sh/sql), [Software Design & Architecture](https://roadmap.sh/software-design-architecture) 
- Al Sweigart’s books
  - [Automate The Boring Stuff With Python](https://www.automatetheboringstuff.com) - free online book that is an incredible resource for someone brand-new to Python (especially if they're a Windows user)
  - [Beyond The Boring Stuff With Python](https://inventwithpython.com/beyond/chapter0.html) - free online book; this is the "SQL" to Automate The Boring Stuff 🤓 - recommended reading for anyone wanting to learn Object-Oriented Programming in Python, among many more topics.  I treat this like "Python 102"
- [Python Cookbook](https://www.oreilly.com/library/view/python-cookbook-3rd/9781449357337) - Bunch of worked examples showing how to do more advanced patterns in Python (ever wondered what the `*args, **kwargs` means?)
- Go look at how other people do data viz: https://www.kaggle.com/code

### 🎼 Orchestration

**Why You Need It**: Data pipelines involve multiple steps and data sources. Orchestration tools help visualize, schedule, and automate these workflows, ensuring tasks run in the right order and at the right time - leading to higher trust in the end product. Data Engineering pipelines tend to be ["DAGs" (Directed Acyclic Graph)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) - basically a left-to-right branching flow. Orchestrators manage DAGs to make sure everything runs successfully in order

- [dbt (Data Build Tool)](http://www.getdbt.com): Write & schedule SQL transformations, test data integrity, document processes. Its core functionality allows you to write SQL code to transform your data and then schedule and automate these transformations
- [Airbyte](https://airbyte.com): Consolidate data from various sources into one warehouse with pre-built connectors for databases, SaaS apps, and more
- [Airflow](https://airflow.apache.org): Programmatically author, schedule, & monitor complex workflows
  - See [Airflow Ecosystem](https://airflow.apache.org/ecosystem/) for options of hosted Airflow (hint, you're probably not going to want to host it yourself unless you want to go real deep into Software Engineering)
- [Dagster](https://dagster.io): Open-source orchestrator for ML, analytics & ETL pipelines, prioritizing code quality & reusability
  - See this "Dagster vs. Others" page for their thoughts on when & why to use it: https://dagster.io/vs
- [Prefect](https://prefect.io): Modern workflow management for complex tasks, emphasizing ease of use & reliability. Has dynamic workflow generation & execution - offers both cloud & on-premise options

### 🧹 Data Quality

**Why You Need It**: Dirty data leads to downstream chaos and bad decisions. Data engineers use these tools to define, test, and monitor data quality standards, ensuring reliable insights

Tools:

- dbt (Data Build Tool): As mentioned in the ["Orchestration"](#-orchestration) section, dbt also plays a significant role in data quality. dbt's testing enables automatic verification of data integrity and freshness
  - [Elementary Data's dbt Test Hub](https://www.elementary-data.com/dbt-test-hub): really nice interface for picking tests given a use case (e.g. Anomaly detection, Schema, Freshness, etc)
- [Datafold](https://www.datafold.com): Track data changes, compare datasets, ensure code changes don't break things
  - Also offers free open-source tool [data-diff](https://www.datafold.com/open-source-data-diff) for table comparisons and migration testing
- [Great Expectations](https://greatexpectations.io/): Framework for writing assertions about your data, promoting data testing, documentation, and profiling
  - Consider [dbt-expectations](https://hub.getdbt.com/calogica/dbt_expectations/latest) package for deploying GE-like tests directly in dbt
- [Soda](https://soda.io): Open-source data reliability tool for monitoring, validating, and documenting data quality with SQL or Python [DSL (Domain-Specific Language)](https://en.wikipedia.org/wiki/Domain-specific_language)

## 📝 Other Notes

- [XKCD #1205: Is it worth the time?](https://xkcd.com/1205): As engineers, we tend to want to try new tools and make our own and our teams' lives easier and more efficient. In typical Randall Munroe fashion, this post is a bit tongue-in-cheek, but I've seriously found myself referencing this pretty often for thinking through whether "the juice is worth the squeeze"
- [Atlanta Data Community](https://github.com/bbrewington/atlanta-data-community) – obviously a local resource, but if you're in some other location and want to contribute, I'm glad to rename the repo and make Atlanta a subfolder!  It's on GitHub...[fork & PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) if you want 😁
- Book, [Flow Engineering](https://www.amazon.com/gp/product/1950508455) by Steve Pereira & Andrew Davis: these guys NAILED it with this one.  As a Data Engineer, you'll run into lots of change management challenges.  This book gives you exact instructions for how to run a couple hour session with a cross-functional team to do "Value Stream Mapping" with a focus on tech/data.  Incredible resource 🤯
- The Karen Martin Group has some really great resources on using "Lean" methodologies in an office setting
  - Free Webinars: https://tkmg.com/webinars/
  - Karen wrote the forward in above book Flow Engineering, and her book [The Outstanding Organization](https://tkmg.com/books/the-outstanding-organization/) is another great resource for systems thinking & operational excellence --> chapter 1 is free to download!

## 🚀 List of Content Creators to Follow

### 📰 Blogs & Newsletters

- [Aimpoint Digital Blog](https://www.aimpointdigital.com/blog): Learn from market-leading experts at Aimpoint: an analytics, data engineering, operations research, and Artificial Intelligence advisory and solution engineering firm
- FUAAANG data blogs: [Meta (**F**acebook/Insta)](https://engineering.fb.com/category/data-infrastructure/), [**U**ber](https://www.uber.com/blog/new-york/data), (let me know if you find **A**pple's), [**A**mazon](https://aws.amazon.com/blogs/big-data/), [**A**irBnB](https://medium.com/airbnb-engineering/data/home), [**N**etflix](https://netflixtechblog.com/), [**G**oogle](https://research.google/blog/label/data-management/)
- [Software Engineering Daily](https://softwareengineeringdaily.com/): because Data Engineering is a subset of Software Engineering ([come at me, bro](https://live.staticflickr.com/6045/6291774282_abd9ae0cce.jpg))
- [benn.substack](https://benn.substack.com/): Benn Stancil has an absolutely unhinged style of writing, and keeps up with data industry, often poking fun at trends he sees.  Get ready to click through to 300 links per blog post (they're pretty fun references)
- [Data Engineering Weekly](https://www.dataengineeringweekly.com/): Solid weekly breakdown of top stories & developments in data / AI space
- [Data \[SQL\] Patterns](https://sqlpatterns.com/): Ergest Xheblati has some seriously innovative takes here...from metric trees, to root cause analysis, to data culture transformation

### 🎧 Podcasts

- [Monday Morning Data Chat](https://open.spotify.com/show/3Km3lBNzJpc1nOTJUtbtMh?si=c4b6a8263ce34d33): Authors of "Fundamentals of Data Engineering", Joe Reis & Matt Housley, chat with data practitioners & leaders about all things data
- [Data Engineering Podcast](https://open.spotify.com/show/2iLvljRGVVIGlJshT5vNDS?si=5ebeeb4ca0154a8c): has solid deep dives on DE topics, with lots of open source founder/contributor types
- [ML Ops Community Podcast](https://open.spotify.com/show/7wZygk3mUUqBaRbBGB1lgh?si=e665aa993b064a29): Most chill tech-y podcast host you'll come across. Demetrios founded the [ML Ops Community](https://mlops.community) and this podcast has been amazing for keeping up with developments in the space (some say ML Ops is a subset of Data Engineering - [come at me, bro](https://live.staticflickr.com/6045/6291774282_abd9ae0cce.jpg))
- [Joe Reis Show](https://open.spotify.com/show/3mcKitYGS4VMG2eHd2PfDN?si=9cc1d3f2ac9f4713)
- [Wharton Moneyball Podcast](https://open.spotify.com/show/7euXqPldw3dB4gX0HP2J5H?si=2e50a50af84744c6)
- [Experiencing Data with Brian T O’Neill](https://open.spotify.com/show/7wVvNYSGGicmX2Nb0XhLl9?si=39eb9a231c164b62)
- [The Changelog: Software Development, Open Source](https://open.spotify.com/show/5bBki72YeKSLUqyD94qsuJ?si=6cdc8a2c48db4c3e)

### 🎥 YouTube

- [Tableau Tim](https://www.youtube.com/@TableauTim): My colleague at Aimpoint - he puts out some incredible content, and will help you stay up to date with the Tableau & analytics ecosystem
- [Andreas Kretz](https://www.youtube.com/@andreaskayy): Founder of [learndataengineering.com](https://www.learndataengineering.com)
- [SuperDataBrothers](https://www.youtube.com/@superdatabros): Two guys who are actually brothers, with an excellent Mario visual theme.  They cover trends and tools in the BI space

### :octocat: GitHub

- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp): Free open source data engineering learning, and keeps up pretty well with modern tooling (great place to get your hands on GCP, Docker, Airflow, dbt, dlt, Python, and Kafka)
- [awesome-data-engineering](https://github.com/igorbarinov/awesome-data-engineering)
- [awesome-dbt](https://github.com/Hiflylabs/awesome-dbt)
- [Awesome Lists generally](https://github.com/topics/awesome-list)