# Java Word Frequency Counter

Counts word frequencies across 5 Project Gutenberg books and compares
single-threaded and multithreaded (ExecutorService) performance.

## Requirements
JDK 17+ and Maven

## Run
    mvn test
    java -cp target/classes WordFrequency

## Output
- top_words.csv: 20 most frequent words
- timings.csv: run times for both versions
