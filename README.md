# Awesome Apache Airflow [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<a href="https://airflow.apache.org/"><img src="https://github.com/jghoman/awesome-apache-airflow/raw/main/airflow-logo.png" align="right" width="150" alt="Apache Airflow logo"></a>

![contrib badge](https://img.shields.io/github/contributors/jghoman/awesome-apache-airflow.svg) ![GitHub commit activity](https://img.shields.io/github/commit-activity/m/jghoman/awesome-apache-airflow?style=plastic)

Platform to programmatically author, schedule, and monitor workflows.

## Contents
- [Vital links](#vital-links)
- [Airflow deployment solutions](#airflow-deployment-solutions)
- [Introductions and tutorials](#introductions-and-tutorials)
- [Best practices, lessons learned and cool use cases](#best-practices-lessons-learned-and-cool-use-cases)
- [Books, blogs, podcasts, and such](#books-blogs-podcasts-and-such)
- [Slide deck presentations and online videos](#slide-deck-presentations-and-online-videos)
- [Libraries, Hooks, Utilities](#libraries-hooks-utilities)
- [Meetups](#meetups)
- [Commercial Airflow-as-a-service providers](#commercial-airflow-as-a-service-providers)
- [Cloud Composer resources](#cloud-composer-resources)
- [Non-English resources](#non-english-resources)
- [Sample projects](#sample-projects)

## Vital links
- [Source code](https://github.com/apache/airflow/) ![Last commit](https://img.shields.io/github/last-commit/apache/airflow) - Official repository, including [releases](https://github.com/apache/airflow/releases).
- [Documentation](https://airflow.apache.org/docs/) - Official documentation.
- [@airflow.apache.org on Bluesky](https://bsky.app/profile/airflow.apache.org) - Official account for project news and announcements.
- [@ApacheAirflow on Twitter](https://twitter.com/ApacheAirflow) - Official account for project news and announcements.

## Airflow deployment solutions
- [Apache Airflow Multi-Tier Free Deployment on Azure](https://azure.microsoft.com/en-us/blog/bitnami-apache-airflow-multi-tier-now-available-in-azure-marketplace/) - A free Azure Resource Manager (ARM) template by Bitnami providing a one-click solution for Airflow deployment on Azure for production use-cases.
- [Integrating Apache Airflow with Apache Ambari](https://medium.com/@mykolamykhalov/integrating-apache-airflow-with-apache-ambari-ccab2c90173) - Mykola Mykhalov walks through using [Apache Ambari](https://ambari.apache.org/) to configure and deploy an Airflow instance.
- [Astronomer Platform](https://www.astronomer.io/product/) - Apache Airflow as a Service on Kubernetes.
- [Introducing KEDA for Airflow](https://www.astronomer.io/blog/the-keda-autoscaler/) - How to use KEDA scaler system to enable autoscaling of celery workers based on data stored in the Airflow metadata database.

## Introductions and tutorials
- [How to Build a Guardrailed AI Agent That Fixes a Broken Airflow Pipeline](https://medium.com/ai-in-plain-english/how-to-build-a-guardrailed-ai-agent-that-fixes-broken-airflow-pipeline-575749e75771) - [Shrividya Hegde](https://www.linkedin.com/in/shrividya-hegde-shri-91562365/) explains how to implement a guardrailed AI agent that self-heals broken Airflow pipelines.
- [Check Email Lists in Apache Airflow](https://email-validation.org/docs/guides/airflow/) - Shows a four-step Dag for uploading a list, starting a validation job, waiting and downloading results, with retry behavior, a credit cap and test addresses.
- [Apache Airflow Zero to Hero — 37-part tutorial series](https://thecodeforge.io/devops/airflow-introduction/) - Free 37-article series covering Airflow 3.x from first install to production (DAGs, TaskFlow API, sensors, Celery/Kubernetes executors, monitoring, CI/CD). Each guide opens with a real production incident and includes runnable code.
- [Apache Airflow Monitoring Metrics](https://youtu.be/xyeR_uFhnD4) - A two-part series by maxcotec on how you can utilize existing Airflow statsd metrics to monitor your airflow deployment on Grafana dashboard via Prometheus. Also learn how to create custom metrics.
- [Introduction to Airflow](https://www.youtube.com/playlist?list=PLzKRcZrsJN_xcKKyKn18K7sWu5TTtdywh) - A web tutorial series by maxcotec for beginners and intermediate users of Apache Airflow.
- [Start Building Better Data Pipelines With apache Airflow](https://blog.delaplex.com/start-building-better-data-pipelines-with-apache-airflow) 2020-Oct - Naman Gupta covers the basics of Airflow and its concepts.
- [Apache Airflow 2.0 Tutorial](https://turbaszek.medium.com/apache-airflow-2-0-tutorial-41329bbf7211) - This article discusses the basic concepts that stand behind Airflow and discusses the problems it solves.
- [Get started with Airflow + Google Cloud Platform + Docker](https://medium.com/@junjiejiang94/get-started-with-airflow-google-cloud-platform-docker-a21c46e0f797) - Step-by-step introduction by [Jayce Jiang](https://medium.com/@junjiejiang94).
- [Apache Airflow for Data Engineers](https://datadank.com/airflow/) - Free 10-lesson course on Airflow 3, from a first DAG to production: TaskFlow, scheduling and timetables, retries, sensors, XCom, executors, testing and CI/CD, plus 50 interview questions.
- [Apache Airflow course on The Work Gym](https://theworkgym.com/airflow/) - Write Dags in a browser workspace (TaskFlow, scheduling, XCom, sensors) with each task checked; first unit free.
- [Apache Airflow Docker Compose Architecture Diagram](https://app.iceshore.ai/en/design/d99356af53bcf424a53.86536934/) - Interactive diagram of the "Running Airflow in Docker" setup (API server, scheduler, Dag processor, Celery worker, triggerer, PostgreSQL, Redis), with each use case traced call by call.
- [Apache Airflow Tutorial: A Daily Sales Report Dag](https://ynteractive.com/content/apache-airflow-daily-sales-report-dag-tutorial) - Free 8-step beginner walkthrough built from the Airflow 3 docs: start Airflow with `airflow standalone`, write a TaskFlow Dag that totals a daily sales CSV by store, trigger it and read the task logs in Grid View.

## Best practices, lessons learned and cool use cases
- [How to Best Use DuckDB with Apache Airflow](https://medium.com/apache-airflow/how-to-best-use-duckdb-with-apache-airflow-63a079160d5d) - Tips on integrating [DuckDB](https://duckdb.org/) into Airflow jobs.
- [Airflow Dag Python Package Management](https://www.youtube.com/watch?v=9pykChPp-X4&t=121s) - Managing python package dependencies across 100+ dags can become painful. It's hard to keep track of which packages are used by which dag, and hard to clean up during DAG removal/upgrade. Learn how KubernetesPodOperator and DockerOperator can fix this. 
- [Airflow Dag Management & Versioning](https://youtu.be/a-4yRne3ba4) - Efficently manage DAGs release process by using Git Submodules.
- [Testing in Airflow Part 2](https://medium.com/@chandukavar/testing-in-airflow-part-2-integration-tests-and-end-to-end-pipeline-tests-af0555cd1a82) - [Chandu Kavar](https://twitter.com/chandukavar) and [Sarang Shinde](https://www.linkedin.com/in/sarang-shinde-219a4873/) have explained Integration Tests and End-to-End Pipeline Tests.
- [Getting started with Data Lineage](https://medium.com/dailymotion/getting-started-with-data-lineage-6307b2b429b3) - [Germain Tanguy](https://www.linkedin.com/in/germain-tanguy/) of [Dailymotion](https://www.dailymotion.com/) shares a data lineage prototype integrated to Apache Airflow.
- [Collaboration between data engineers, data analysts and data scientists](https://medium.com/dailymotion/collaboration-between-data-engineers-data-analysts-and-data-scientists-97c00ab1211f) - [Germain Tanguy](https://www.linkedin.com/in/germain-tanguy/) of [Dailymotion](https://www.dailymotion.com/) shares how to efficiently release in production by collaboration with Apache Airflow.
- [Using Apache Airflow’s Docker Operator with Amazon’s Container Repository](https://lucid.co/techblog/2019/03/22/using-apache-airflows-docker-operator-with-amazons-container-repository/) - [Brian Campbell](https://www.linkedin.com/in/bvcampbell3) of [Lucid](https://www.lucidchart.com/) has tips for integrating AWS's [ECR](https://aws.amazon.com/ecr/) service with Airflow's DockerOperator.
- [Airflow: Lesser Known Tips, Tricks, and Best Practises](https://medium.com/datareply/airflow-lesser-known-tips-tricks-and-best-practises-cf4d4a90f8f) - [Kaxil Naik](https://www.linkedin.com/in/kaxil/) has explained the lesser-known yet very useful tips and best practises on using Airflow.
- [Testing in Airflow Part 1](https://medium.com/@chandukavar/testing-in-airflow-part-1-dag-validation-tests-dag-definition-tests-and-unit-tests-2aa94970570c) - [Chandu Kavar](https://twitter.com/chandukavar) has explained different categories of tests in Airflow. It includes DAG Validation Tests, DAG Definition Tests, and unit tests.
- [Lessons learnt while Airflow-ing](https://medium.com/@nehiljain/lessons-learnt-while-airflow-ing-32d3b7fc3fbf) and [Airflow Part 2: Lessons learned](https://medium.com/snaptravel/airflow-part-2-lessons-learned-793fa3c0841e) - [Nehil Jain](https://twitter.com/nehiljain) has written a two-part series that covers the value of workflow schedulers, some best practices and pitfalls he found while working with Airflow.  The [second article](https://medium.com/snaptravel/airflow-part-2-lessons-learned-793fa3c0841e) in particular includes many production tips.
- [What we learned migrating off Cron to Airflow](https://medium.com/videoamp/what-we-learned-migrating-off-cron-to-airflow-b391841a0da4) - [Katie Macias](https://medium.com/@katiemacias) describes [VideoAmp](https://www.videoamp.com/)'s Data Engineering's journey from cron to Airflow.
- [Under the Hood: Building AIR at Qubole](https://www.qubole.com/blog/hood-building-air-qubole/) - [Sreenath Kamath](https://www.linkedin.com/in/sreenath-kamath-66a1b970/) and [Rajat Venkatesh](https://twitter.com/vrajat) write about building [Qubole](https://www.qubole.com/)'s [data discovery, insights and recommendations platform](https://www.qubole.com/blog/building-qdsair-infrastructure/) atop Airflow.
- [Airflow: Why is nothing working? - TL;DR Airflow’s SubDagOperator causes deadlocks](https://medium.com/bluecore-engineering/airflow-why-is-nothing-working-f705eb6b7b04) by Jessica Laughlin - Deep dive into troubleshooting a troublesome Airflow DAG with good tips on how to diagnosis problems.
- [Apache Airflow as an External scheduler for distributed systems](https://medium.com/@rako/apache-airflow-as-an-external-scheduler-for-distributed-systems-53b7354d3e48) - [Arunkumar](https://medium.com/@rako) suggests using Airflow as a simple external scheduler for a distributed system.
- [How Sift Trains Thousands of Models using Apache Airflow](https://engineering.siftscience.com/sift-trains-thousands-models-using-apache-airflow/) - Summary of [Sift Science](https://siftscience.com/)'s deployment strategy for its machine learning model pipelines.
- [Airflow Lessons from the Data Engineering Front in Chicago](https://medium.com/stanton-ventures-insights/airflow-lessons-from-the-data-engineering-front-in-chicago-9489e6ad5c3d) - [Alison Stanton](https://twitter.com/alison985) provides a list of tips to avoid gotchas in Airflow jobs.
- [Data’s Inferno: 7 Circles of Data Testing Hell with Airflow](https://medium.com/wbaa/datas-inferno-7-circles-of-data-testing-hell-with-airflow-cef4adff58d8) - The Wholesale Banking Advanced Analytics team at ING details how they torture test their Airflow DAGs before deployment.
  - [Data Testing with Airflow repository](https://github.com/danielvdende/data-testing-with-airflow)
- [Using Apache Airflow to Create Data Infrastructure in the Public Sector](https://www.astronomer.io/blog/using-apache-airflow-to-create-data-infrastructure/) - Despite an unfortunately very heavy sales pitch tone, this article blog post describes how [ARGO Labs](http://www.argolabs.org/), a non-profit data organization, utilizes Airflow for ETLing in public sector data.
- [ETL with airflow](https://gtoonstra.github.io/etl-with-airflow/) - ETL core principles and several end-to-end docker-based examples including Kimball, Data Vault on Hive and some simpler examples.
- [Productionizing ML with workflows at Twitter](https://blog.x.com/engineering/en_us/topics/insights/2018/ml-workflows.html) - In depth post on why and how Twitter use Airflow for ML workflows including including custom operators and a custom UI embedded in in the Airflow web interface.
- [Upgrading Airflow with Zero Downtime](https://medium.com/flatiron-engineering/upgrading-airflow-with-zero-downtime-8df303760c96) - A detailed article on how to deploy Airflow with zero downtime.
- [Breaking up the Airflow DAG monorepo](https://tech.scribd.com/blog/2020/breaking-up-the-dag-repo.html) - This post describes how to support managing Airflow DAGs from multiple Git repos through S3.
- [Improving Performance of Apache Airflow Scheduler](https://medium.com/databand-ai/improving-performance-of-apache-airflow-scheduler-507f4cb6462a) - A story of an adventure that allowed Databand to speed up DAG parsing time 10 times.
- [How SSENSE is using Apache Airflow to do Data Lineage on AWS](https://medium.com/ssense-tech/principled-data-engineering-part-ii-data-governance-30297abb2446) - Exploring the fundamental themes of architecting and governing a data lake on AWS using Apache Arflow.
- [Complex tasks orchestration at Hurb with Apache Airflow](https://medium.com/hurb-engineering/complex-tasks-orchestration-at-hurb-with-apache-airflow-dcb423c4dee6) - This post shows how Hurb uses Apache Airflow to orchestrate complex tasks and how it leverages DAG dynamic creation to improve development speed.
- [Automating data export from CrateDB to S3 with Apache Airflow](https://community.crate.io/t/cratedb-and-apache-airflow-part-one/901) - A tutorial on how to automate recurrent queries in [CrateDB](https://crate.io/) with Apache Airflow, such as periodic data export to Amazon S3.
- [Implementation of Data Retention Policy with CrateDB and Apache Airflow](https://community.crate.io/t/cratedb-and-apache-airflow-implementation-of-data-retention-policy/913) - A step by step tutorial on how to implement effective data retention policy with [CrateDB](https://crate.io/) and Apache Airflow.
- [Ingesting NYC Taxi Data From S3 Into CrateDB](https://community.crate.io/t/cratedb-and-apache-airflow-building-a-data-ingestion-pipeline/926) - Describes how to build a database ingestion pipeline in Airflow by loading CSV files from S3 into [CrateDB](https://crate.io/).

## Books, blogs, podcasts, and such
- [Maxime Beauchemin](https://medium.com/@maximebeauchemin) - Maxime's blog on medium that gives insight into the philosophy behind Apache Airflow.
- [Robert Chang](https://medium.com/@rchang) - Blog posts about data engineering with Apache Airflow, explains why and has examples in code.
- [Handling Airflow logs with Kubernetes Executor](https://szeevs.medium.com/handling-airflow-logs-with-kubernetes-executor-25c11ea831e4) - A blogpost that outlines how you can set up remote S3 logging when using KubernetesExecutor, without creating complex infrastructure.
- [Airflow 2.0: DAG Authoring Redesigned](https://turbaszek.medium.com/airflow-2-0-dag-authoring-redesigned-651edc397178) - Blog post about new ways of writing DAGs in Airflow 2.0.
- [Airflow 2.0 Providers](https://higrys.medium.com/airflow-2-0-providers-1bd21ba3bd93) - Blog post about providers packages in Airflow 2.0.

## Slide deck presentations and online videos
- 2020-Feb: [Apache Airflow @ Umuzi.org](https://www.youtube.com/watch?IAmWKZDmvek) - [Sheena O'Connell](https://twitter.com/sheena_oconnell) discusses how South Africa-based tech bootcamp [Umuzi](https://www.umuzi.org/) uses Airflow.
- [Apache Airflow YouTube tutorials](https://www.youtube.com/playlist?list=PL79i7SgJCJ9hu5GqcA091h6zuewmsvSyy) - [Marc Lamberti](https://twitter.com/marclambertiml) has created a series of YouTube tutorials covering many aspects of Airflow concepts, configuration and deployment.
- [Advanced Data Engineering Patterns with Apache Airflow](https://www.youtube.com/watch?23_1WlxGGM4) - Video of [Maxime Beauchemin](https://medium.com/@maximebeauchemin)'s talk that briefly introduces Airflow and then goes into more advanced use cases, including self-servive SQL queries, building A/B testing metrics frameworks and machine learning feature extraction all via Airflow.  The slides are available separately [here](https://prezi.com/p/adxlaplcwzho/advanced-data-engineering-patterns-with-apache-airflow/).
- [Building Better Data Pipelines using Apache Airflow](https://www.slideshare.net/r39132/building-better-data-pipelines-using-apache-airflow-94060954) - Slides from Sid Anand's talk at QCon 18 with a thorough overview of Airflow and its architecture.
- [Data Pipeline Management](https://www.youtube.com/watch?mjn1LAZ_Y38) - [Ben Goldberg](https://www.linkedin.com/in/benjamin-goldberg-50247169/) walks the Chicago Kubernetes Meetup through how [SpotHero](https://spothero.com/) uses Airflow. Additionally, Ben has a very [complete slidedeck](https://docs.google.com/presentation/d/1hc12cFs5TmEajLwYNASLwz_C17Q5tyd__6oXzI16A9A/edit#slide=id.g320d39a12c_0_1017) of how Airflow plays within Kubernetes.
- [How I learned to time travel, or, data pipelining and scheduling with Airflow](https://www.slideshare.net/LauraLorenz4/how-i-learned-to-time-travel-or-data-pipelining-and-scheduling-with-airflow) - Comprehensive deck by [Laura Lorenz](https://twitter.com/lalorenz6) for why Airflow is necessary and how [Industry Dive](https://www.industrydive.com/) uses it.
- [Introduction to Apache Airflow - Data Day Seattle 2016](https://www.slideshare.net/r39132/introduction-to-apache-airflow-data-day-seattle-2016) - Sid Anand gives a thorough introduction to Airflow and how it was used at Agari.
- [Elegant data pipelining with Apache Airflow](https://www.youtube.com/watch?v=neuh_2_zrt8) - Talks from [Bolke de Bruin](https://twitter.com/bolke2028) and Fokko Driesprong at PyData Amsterdam 2018 about methodologies that provide clarity in ETL using Airflow.
- [Manageable data pipelines with Airflow and Kubernetes](https://youtu.be/bcF24AdG1o4) - Talk by [Jarek Potiuk](https://github.com/potiuk) and [Szymon Przedwojski](https://github.com/sprzedwojski). A introductory talk on Airflow from GDG Warsaw DevFest 2018.
- [Migrating Apache Oozie Workflows to Apache Airflow](https://www.youtube.com/watch?8L1F-6t_6Ao) - Talk from [Szymon Przedwojski](https://github.com/sprzedwojski) from Airflow Bay Area Meetup June 2018 about Oozie-to-Airflow migration tool.
- [Building data lakes with Apache Airflow](https://www.youtube.com/watch?MM8tfTrcnfk) - Talk by [Bas Harenslak](https://github.com/BasPH) and [Julian de Ruiter](https://github.com/jrderuiter) at the Amsterdam Apache Airflow September 2018 meetup about building data lakes with Apache Airflow as the spider in the web managing all data flows.
- [First Warsaw Apache Airflow Meetup](https://youtu.be/Nr4Pp1SNXeU) - Live streamed recording from the first Apache Airflow Meetup in Warsaw in October 2019.
- [What's coming in Apache Airflow 2.0](https://youtu.be/znowFIBK1lk) - joint talk by [Ash Berlin-Taylor](https://github.com/ashb), [Kaxil Naik](https://github.com/kaxil), [Jarek Potiuk](https://github.com/potiuk), [Kamil Breguła](https://github.com/mik-laj), [Daniel Imbermann](https://github.com/dimberman), and [Tomek Urbaszek](https://github.com/turbaszek) at the [Online NYC Meetup, 13th of May 2020](https://www.meetup.com/NYC-Apache-Airflow-Meetup/events/270483933/)
- [Airflow Breeze - Development and Test Environment for Apache Airflow](https://youtu.be/4MCTXq-oF68) - Screencast showing how to use Breeze environment by [Jarek Potiuk](https://github.com/potiuk).

## Libraries, Hooks, Utilities
- [airflow-provider-bedrock-observability](https://github.com/haravindreddyrajula/airflow-provider-bedrock-observability) ![Last commit](https://img.shields.io/github/last-commit/haravindreddyrajula/airflow-provider-bedrock-observability) - Apache Airflow provider that records every Amazon Bedrock InvokeModel request made in a task, including SDK retries, back-off time, throttling, cache tokens and estimated cost, with a Streamlit dashboard.
- [airflow-provider-automatio](https://github.com/automatio-co/airflow-provider-automatio) ![Last commit](https://img.shields.io/github/last-commit/automatio-co/airflow-provider-automatio) - Apache Airflow provider package for [Automatio](https://automatio.ai) with a hook and operators to run AI agent tasks, search the web and read pages from a DAG.
- [airflow-exporter](https://github.com/epoch8/airflow-exporter) ![Last commit](https://img.shields.io/github/last-commit/epoch8/airflow-exporter) - Plugin that exposes DAG and task metrics, such as run status and duration, to a Prometheus-compatible endpoint; version 2.x supports Airflow 3.
- [airflow-provider-grades](https://github.com/smart-sites/airflow-provider-grades) - Provider for Grades.com reviews: a hook, operators and a sensor to load customer reviews and rating totals from Google and other review sites into Airflow pipelines.
- [Kovallent](https://github.com/kovallent/kovallent) - Lets a coding agent audit Airflow DAG code through its local MCP server, kov mcp, checking for missing required parameters, hardcoded credentials and infrastructure pinned to one environment; kov mcp is not a sandbox, and the pull request passes only when Kovallent exits 0 in CI.
- [astronomer-cosmos](https://github.com/astronomer/astronomer-cosmos) - Run dbt Core projects as Apache Airflow DAGs and TaskGroups, rendering each dbt model as an Airflow task. ![Last commit](https://img.shields.io/github/last-commit/astronomer/astronomer-cosmos.svg)
- [Windzak](https://windzak.com) - Mobile app for iOS and Android to monitor and manage Apache Airflow 3: view DAG runs, read task logs, trigger runs and retry failed tasks. Free for one deployment, with a paid Pro subscription.
- [airflow-provider-shopsavvy](https://github.com/shopsavvy/airflow-provider-shopsavvy) ![Last commit](https://img.shields.io/github/last-commit/shopsavvy/airflow-provider-shopsavvy) - Apache Airflow provider package for [ShopSavvy](https://shopsavvy.com/) with operators, hooks, and sensors for product price data ETL pipelines.
- [airflow-provider-unirate](https://github.com/UniRate-API/airflow-provider-unirate) ![Last commit](https://img.shields.io/github/last-commit/UniRate-API/airflow-provider-unirate) - Apache Airflow provider package for [UniRateAPI](https://unirateapi.com/) with hooks, operators, and a rate-change sensor for real-time and historical currency exchange rates.
- [Domino](https://github.com/Tauffer-Consulting/domino) ![Last commit](https://img.shields.io/github/last-commit/Tauffer-Consulting/domino) - Open source Graphical User Interface platform for creating data and Machine Learning workflows (DAGs) with no-code, visually intuitive drag-and-drop actions. It is also a standard for publishing and sharing your Python code so it can be automatically used by anyone, directly in the GUI.
- [Airflow-Helper](https://github.com/xnuinside/airflow-helper) ![Last commit](https://img.shields.io/github/last-commit/xnuinside/airflow-helper) - Sets up Airflow Variables, Connections, and Pools from a YAML configuration file.
- [AirFly](https://github.com/ryanchao2012/airfly) ![Last commit](https://img.shields.io/github/last-commit/ryanchao2012/airfly) - Auto generate Airflow's dag.py on the fly.
- [Airflow Provider Registry](https://airflow.apache.org/registry/) - Official registry of Airflow provider packages, including operators, hooks, sensors, and more.
- [airflow-maintenance-dags](https://github.com/teamclairvoyant/airflow-maintenance-dags) ![Last commit](https://img.shields.io/github/last-commit/teamclairvoyant/airflow-maintenance-dags) - Clairvoyant's repo of Airflow DAGs that operate on Airflow itself, clearing out various bits of the backing metadata store.
- [dag-factory](https://github.com/ajbosco/dag-factory) ![Last commit](https://img.shields.io/github/last-commit/ajbosco/dag-factory) - A library for dynamically generating Apache Airflow DAGs from YAML configuration files.
- [whirl](https://github.com/godatadriven/whirl) ![Last commit](https://img.shields.io/github/last-commit/godatadriven/whirl) - Fast iterative local development and testing of Apache Airflow workflows.
- [airflow-code-editor](https://github.com/andreax79/airflow-code-editor) ![Last commit](https://img.shields.io/github/last-commit/andreax79/airflow-code-editor) - A plugin for Apache Airflow that allows you to edit DAGs in browser.
- [Oozie to Airflow](https://github.com/GoogleCloudPlatform/oozie-to-airflow) ![Last commit](https://img.shields.io/github/last-commit/GoogleCloudPlatform/oozie-to-airflow) - A tool to easily convert between [Apache Oozie](http://oozie.apache.org/) workflows and Apache Airflow workflows.
- [gusty](https://github.com/chriscardillo/gusty) ![Last commit](https://img.shields.io/github/last-commit/chriscardillo/gusty) - Create a DAG using any number of YAML, Python, Jupyter Notebook, or R Markdown files that represent individual tasks in the DAG. gusty also configures dependencies, DAGs, and TaskGroups, features support for your local operators, and more. A fully containerized demo is available [here](https://github.com/chriscardillo/gusty-demo).
- [Meltano](https://www.meltano.com) - Open source, self-hosted, CLI-first, debuggable, and extensible ELT tool that embraces [Singer](https://www.singer.io) for extraction and loading, leverages [dbt](https://www.getdbt.com) for transformation, and [integrates with Airflow for orchestration](https://meltano.com/#orchestration).
- [ingestr](https://github.com/bruin-data/ingestr) ![Last commit](https://img.shields.io/github/last-commit/bruin-data/ingestr) - CLI tool to copy data between any source and destination with a single command. Use with BashOperator to load data from 50+ sources (PostgreSQL, MongoDB, Salesforce, etc.) into your warehouse.
- [Bruin](https://github.com/bruin-data/bruin) ![Last commit](https://img.shields.io/github/last-commit/bruin-data/bruin) - Data ingestion and transformation layer with SQL and Python support. Ingests from 50+ sources (like Airbyte/Fivetran) and transforms (like dbt). Can be triggered from Airflow DAGs or run standalone. Includes built-in data quality checks.
- [Airflow Vars](https://github.com/omerzamir/airflow-vars) ![Last commit](https://img.shields.io/github/last-commit/omerzamir/airflow-vars) - A CLI for variables management, created for CD-Pipelines in order to allow robust and safe variables management.
- [airflow-priority](https://github.com/airflow-laminar/airflow-priority) ![Last commit](https://img.shields.io/github/last-commit/airflow-laminar/airflow-priority) - Priority Tags (P1, P2, etc) for Airflow DAGs with automated alerting to Datadog, New Relic, Slack, Discord, and more.
- [airflow-config](https://github.com/airflow-laminar/airflow-config) ![Last commit](https://img.shields.io/github/last-commit/airflow-laminar/airflow-config) - [Pydantic](https://pydantic.dev) / [Hydra](https://hydra.cc) based configuration system for DAG and Task arguments.
- [airflow-supervisor](https://github.com/airflow-laminar/airflow-supervisor) ![Last commit](https://img.shields.io/github/last-commit/airflow-laminar/airflow-supervisor) - Easy-to-use [supervisor](http://supervisord.org) integration for long running or "always on" DAGs.
- [dlt](https://github.com/dlt-hub/dlt) ![Last commit](https://img.shields.io/github/last-commit/dlt-hub/dlt) - Open-source Python library ([data load tool](https://dlthub.com/)) for building data pipelines with schema inference and incremental loading. Includes an [Airflow helper](https://dlthub.com/docs/walkthroughs/deploy-a-pipeline/deploy-with-airflow-composer) to convert dlt pipelines into Airflow DAGs/TaskGroups.
- [airflow-provider-darkmoon](https://github.com/ASCIT31/airflow-provider-darkmoon) ![Last commit](https://img.shields.io/github/last-commit/ASCIT31/airflow-provider-darkmoon) - Apache Airflow provider package for [Darkmoon](https://github.com/ASCIT31/Dark-Moon), an autonomous AI penetration testing platform, with a hook, operators and a sensor to start a pentest campaign from a DAG, wait for it and gate the pipeline on finding severity; requires a self-hosted Darkmoon Pro dashboard API.
- [SWFactory](https://github.com/zozo123/ariflow-swfactory) ![Last commit](https://img.shields.io/github/last-commit/zozo123/ariflow-swfactory) - Software factory that uses Airflow as the lifecycle scheduler for coding agents, turning GitHub issues into tested, reviewed pull requests with human approval gates and retained evidence.
- [Airflow Logs Cleanup](https://github.com/ysskrishna/airflow-logs-cleanup) ![Last commit](https://img.shields.io/github/last-commit/ysskrishna/airflow-logs-cleanup) - Script and Airflow DAG that delete old log files and empty directories to free disk space.
- [Dagwick](https://github.com/dagwick/dagwick) ![Last commit](https://img.shields.io/github/last-commit/dagwick/dagwick) - Airflow 3 plugin and CLI that grades each DAG from A to F on reliability, scheduling, ownership, performance, observability and security checks, with a suggested fix for every failed check.

## Meetups
- [Australia Apache Airflow Meetup](https://www.meetup.com/Melbourne-Apache-Airflow-Meetup/)
- [Bangalore Apache Airflow Meetup](https://www.meetup.com/Bangalore-Apache-Airflow-Meetup/)
- [Bay Area Apache Airflow Meetup](https://www.meetup.com/Bay-Area-Apache-Airflow-Incubating-Meetup)
- [London Apache Airflow Meetup](https://www.meetup.com/London-Apache-Airflow-Meetup/)
- [New York City Apache Airflow Meetup](https://www.meetup.com/NYC-Apache-Airflow-Meetup/)
- [Paris Apache Airflow Meetup](https://www.meetup.com/Paris-Apache-Airflow-Meetup/)
- [Portland Apache Airflow Meetup](https://www.meetup.com/Portland-Apache-Airflow-Meetup/)
- [Tokyo Apache Airflow Meetup](https://www.meetup.com/Tokyo-Apache-Airflow-incubating-Meetup/)

## Commercial Airflow-as-a-service providers
- [Google Cloud Composer](https://cloud.google.com/composer/) - A managed service built atop Google Cloud and Airflow.
- [Qubole](http://docs.qubole.com/en/latest/user-guide/airflow/) - Mainly known as a service-and-support company for Apache Hive, but also provides Airflow as a component of its platform.
- [Astronomer.io](https://www.astronomer.io/) - Astronomer provides complete ETL lifecycle solutions and appears to be entirely focused on providing Airflow-based products.
- [AWS MWAA](https://aws.amazon.com/managed-workflows-for-apache-airflow/) - Amazon Managed Workflows for Apache Airflow (MWAA) is a managed orchestration service for Apache Airflow that makes it easier to set up and operate end-to-end data pipelines in the cloud at scale.

## Cloud Composer resources

*This section contains articles that apply to Cloud Composer — a service built by Google Cloud based on Apache Airflow. Tricks and solutions are described here that are intended for Cloud Composer, but may be applicable to vanilla Airflow.*

- [Enabling Autoscaling in Google Cloud Composer](https://medium.com/traveloka-engineering/enabling-autoscaling-in-google-cloud-composer-ac84d3ddd60) - Supercharge your Cloud Composer deployment while saving up some cost during idle periods.
- [Scale your Composer environment together with your business](https://cloud.google.com/blog/products/data-analytics/scale-your-composer-environment-together-your-business) - The Celery Executor architecture and ways to ensure high scheduler performance.
- [The Smarter Way of Scaling With Composer’s Airflow Scheduler on GKE](https://medium.com/swlh/the-smarter-way-of-scaling-with-composers-airflow-scheduler-on-gke-88619238c77b) - [Roy Berkowitz](https://www.linkedin.com/in/roy-berkowitz-19922aa9/) discusses more effective use of nodes in the Cloud Composer service.
- [Better together: orchestrating your Data Fusion pipelines with Cloud Composer](https://cloud.google.com/blog/products/data-analytics/easier-management-for-cloud-etl-elt-pipelines) - [Rachael Deacon-Smith](https://www.linkedin.com/in/rachael-deacon-smith-82660172) provides an overview of the operator for Datafusion use case on Cloud Composer.

## Non-English resources
- [Airflow Documentation-Chinese](https://airflow.apachecn.org) - (🇨🇳Chinese) [Apachecn](https://github.com/apachecn) has translated the Airflow official documentation.
- [Airflowはすごいぞ！100行未満で本格的なデータパイプライン](https://qiita.com/hankehly/items/1f02a34740276d1b8f0f) - (🇯🇵Japanese) [Hank Ehly](https://github.com/hankehly) gives a comprehensive introduction to Airflow's main concepts, and demonstrates how to create a data pipeline in less than 100 lines of code.
- [AirflowのタスクログをS3に保存する方法](https://qiita.com/hankehly/items/5e2493cdf2c95ae42449) - (🇯🇵Japanese) [Hank Ehly](https://github.com/hankehly) shows step-by-step how to configure sending task logs to AWS S3.
- [【徹底解説】Airflow Fluentd Elasticsearch Docker の連携方法](https://qiita.com/hankehly/items/f525465bba8b47da0b76) - (🇯🇵Japanese) [Hank Ehly](https://github.com/hankehly) describes how to handle worker task logs with Fluentd, Elasticsearch and Docker.
- [Airflow - Automatizando seu fluxo de trabalho](https://speakerdeck.com/gilsondev/airflow-automatizando-seu-fluxo-de-trabalho) - (🇧🇷Portuguese) [Gilson Filho](https://github.com/gilsondev)'s overview of Airflow, concept and basic use.

## Sample projects

- [Google Cloud Platform Public Datasets Pipelines](https://github.com/GoogleCloudPlatform/public-datasets-pipelines) ![Last commit](https://img.shields.io/github/last-commit/GoogleCloudPlatform/public-datasets-pipelines) - Cloud-native, data pipeline architecture for onboarding datasets to the Google Cloud Public Datasets Program.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first. New items are generally added at the top of each section, so fresher items are featured more prominently. Thanks to everyone who has contributed to this list!

<a href="https://github.com/jghoman/awesome-apache-airflow/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=jghoman/awesome-apache-airflow" alt="awesome-apache-airflow contributors" />
</a>
