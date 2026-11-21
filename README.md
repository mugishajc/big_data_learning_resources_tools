# Big Data Learning Resources and Tools

Revision material, past-paper answers and hands-on labs for **MIT 91205 Big Data Analytics** (Hadoop, Hive, Pig, Spark), plus a short list of the best free resources for learning these tools properly.

Shared by students, for students. Corrections and additions are welcome.

## Pick your path

**Revising for a CAT or exam (1 to 3 days left)**
1. Do the real past papers: [CAT, July 2026](<cat-past-papers/CAT past paper July 2026 (questions and answers).pdf>) and [final exams](<cat-past-papers/Final exam past papers (questions and answers).pdf>). Each PDF has the question paper first, then short model answers.
2. Read the [cheat sheet](cheatsheet/big-data-cheatsheet.pdf) (3 pages, all four days).
3. Work through the [review questions and answers PDF](past-papers/past-papers-and-answers.pdf), or the same answers per day in [`answers/`](answers).
4. Finish with [the 40 most-asked questions](answers/most-asked-questions.md), and cover the answer before you read it.

**Learning the course properly (a week or more)**
1. One day at a time: slides first, then the matching answers file, then the lab.
2. Run the [labs](labs): the same dataset in Spark, MapReduce, Hive and Pig, so you can see how each tool works.
3. Read the first two rows of each table in [RESOURCES.md](RESOURCES.md).

**Learning the tools for work**
Go straight to [RESOURCES.md](RESOURCES.md) and [labs/01-spark](labs/01-spark). The best follow-up course is the free [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp).

## What is in here

```
cat-past-papers/               Real past papers with short model answers
  CAT past paper July 2026 (questions and answers).pdf
  Final exam past papers (questions and answers).pdf   July 2026 and October 2025
  answers/                     The same answers in Markdown
answers/                       Answers in Markdown, readable on GitHub
  day1-foundations.md          5 V's, CAP, ACID vs BASE, partitioning, Lambda vs Kappa (16 Q)
  day2-hadoop-mapreduce.md     HDFS, YARN, MapReduce review questions (15 Q)
  day3-hive-pig.md             Hive and Pig review questions (15 Q)
  day3-assignment.md           Day 3 assignment, answers with reasons (15 Q)
  day4-spark.md                Spark review questions, explain() guide (15 Q)
  most-asked-questions.md      40 frequent CAT and exam questions, jobs/stages exercises
past-papers/
  past-papers-and-answers.pdf  Everything in answers/ as one printable PDF
  day3-assignment-answers.pdf  Day 3 assignment answer sheet
  by-topic/                    The same answers, one PDF per day (print only what you need)
cheatsheet/
  big-data-cheatsheet.pdf      3-page summary of Days 1 to 4
  cheatsheet.html              Source of the PDF
labs/                          Runnable exercises on one sample dataset
  data/                        sales, products, stores CSVs (+ generator)
  01-spark/                    RDD vs DataFrame vs SQL, broadcast and anti joins
  02-mapreduce-python/         Hadoop Streaming mapper and reducer in Python
  03-hive/                     External/managed tables, partitions, buckets, views
  04-pig/                      The same questions as a Pig Latin dataflow
day5-kafka-spark-structured-streaming/   Day 5 tutorial notebook: Kafka, watermarks, checkpoints
day6-nosql-governance-security/          Day 6 tutorial notebook: NoSQL, data quality, security
RESOURCES.md                   Curated free resources by topic, all links checked
scripts/build_pdfs.sh          Rebuilds both PDFs after you edit the sources
```

## Course map

| Day | Topic | Answers | Lab |
|---|---|---|---|
| 1 | Big Data and distributed systems foundations | [day1](answers/day1-foundations.md) | |
| 2 | HDFS, YARN, MapReduce | [day2](answers/day2-hadoop-mapreduce.md) | [02-mapreduce-python](labs/02-mapreduce-python) |
| 3 | Hive and Pig | [day3](answers/day3-hive-pig.md), [assignment](answers/day3-assignment.md) | [03-hive](labs/03-hive), [04-pig](labs/04-pig) |
| 4 | Apache Spark | [day4](answers/day4-spark.md) | [01-spark](labs/01-spark) |
| 5 | Kafka and Structured Streaming | [Day 5 tutorial](<day5-kafka-spark-structured-streaming/Day 5 Tutorial Assignment_Mugisha Jean Claude_26016815.ipynb>) | notebook, 7 labs |
| 6 | NoSQL, governance, security | [Day 6 tutorial](<day6-nosql-governance-security/Day 6 Tutorial Assignment_Mugisha Jean Claude_26016815.ipynb>) | notebook, 7 labs |

## Run the Spark lab in two minutes

```bash
git clone https://github.com/mugishajc/big_data_learning_resources_tools.git
cd big_data_learning_resources_tools
python3 -m venv .venv && source .venv/bin/activate
pip install pyspark
cd labs/01-spark && python sales_three_ways.py --pause   # Spark UI at http://localhost:4040
```

Spark 4 needs Java 17 or 21 (`java -version`). More detail in [labs/README.md](labs/README.md).

The Day 5 and Day 6 notebooks install what they need in their first cell (`pyspark` for Day 5; `mongomock`, `faker`, `cryptography`, `networkx` for Day 6). Open one in Jupyter and run all cells. Day 5 takes a few minutes because it starts Spark; Day 6 runs in under a minute and needs no database server.

## How to study with this

- Answer the question yourself first, then compare. Reading answers without trying gives a false sense of knowing.
- For every "compare X and Y" question, be able to draw the table from memory.
- For Spark, be able to count jobs, stages and tasks from a short code snippet; it comes up often (see Q27 to Q29 in the most-asked file).
- Run at least one lab. Seeing a shuffle in the Spark UI makes the theory stick.

## Contributing

Found a mistake, or have a better explanation or a past question we missed? Open an issue or a pull request. Keep answers short and in plain language, and say which day the question comes from. After editing anything in `answers/` or `cheatsheet/`, run `./scripts/build_pdfs.sh` so the PDFs stay in sync.

## Note

These are student notes written to help revision. They do not replace the lecture slides, and they are not official course material. The lecture slides are not included here; get them from the course page.
