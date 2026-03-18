Patent Dataset for Retrieval and Segmentation
This repository contains the code and prompts used to construct the patent retrieval and segmentation datasets described in our paper. The datasets are built from patent documents crawled from Google Patents and processed using large language models (LLMs) with carefully designed prompt templates.

Dataset Overview
We provide two types of datasets:

Retrieval Dataset – Question–context–answer triples for evaluating patent retrieval systems.

Segmentation Dataset – Question–fragment pairs with annotated text boundaries for evaluating passage-level retrieval or reading comprehension.

Both datasets are generated through a semi-automatic pipeline combining LLM-based generation and manual verification. All data are released in Excel format for easy access and integration.

1. Retrieval Dataset
Construction Pipeline
Crawling: Patent documents are downloaded from Google Patents in JSON format.

Conversion: Each JSON file is converted into a standalone Markdown file representing the full text of a patent.

Generation: Using the RAGAS evaluation toolkit and the prompt template below, an LLM reads each Markdown file and generates:

User queries (questions)

Reference contexts (supporting text from the patent)

Ground-truth answers

Export & Verification: The generated QA pairs are saved to an Excel file, followed by manual inspection to ensure correctness and reliability.

Prompt Template for Retrieval Dataset Construction
text
Persona: Patent Technology Researcher

Role Description:
A researcher specializing in patent technology analysis who asks questions
from a technical perspective and focuses on the core methods, application
scenarios, and technical details of inventions. All questions and answers
must be generated in English.

Example Question:
In the patent, how does the document structured data embedding method
enable the editing and management of structured data tags through a
template generator and a document editor? What specific technical
mechanisms are used to control data accuracy in this method?

Requirements:
- All questions and answers must be written in English.
- The question must not contain any patent numbers.

Generation Constraints:
- Use accurate Chinese technical terminology.
- Each question must include at least one specific technical term
  (e.g., algorithm name, system component, method name, or technical parameter).
- Questions should be generated based on the technical field,
  the invention content, and the detailed embodiments described in the patent text.
- Questions should focus on the core methods, implementation steps,
  and technical details of the proposed technical solution.
2. Segmentation Dataset
Construction Pipeline
Crawling: Same as above – patent JSON files are obtained from Google Patents.

Aggregation: All JSON files are merged into a single Markdown document to facilitate structured reading by the LLM.

Generation: A dedicated prompt (see below) guides the LLM to extract question–fragment pairs from the aggregated patent text. For each generated question, the model returns:

The question

One or more text fragments (with start and end chunk indices) that contain the answer

Export & Verification: Results are written to an Excel file. Each entry is manually reviewed to verify the alignment between the question and the annotated fragments and to ensure the fragment boundaries are accurate.

Prompt Template for Segmentation Dataset Construction
text
Task Description:
You are an agent responsible for generating questions based on the
provided text. Your task is to generate a question and identify the
relevant parts of the text that support the answer.

Instructions:
1. For each provided text segment, generate one question that can
   only be answered using factual information from the text.
2. Extract all key facts that can answer the generated question.
3. Format the response in JSON with the following fields:
   - question: A question directly related to the extracted facts.
                The question must be answerable only using the provided text.
   - references: A list of JSON objects containing:
        - content: The text segment that answers the question.
        - start_chunk: The index of the starting chunk.
        - end_chunk: The index of the ending chunk (inclusive).

Constraints:
- Make the generated question specific.
- Do not generate questions that involve multiple topics.
- Do not generate questions requiring more than five references.
- Do not use the word "and" in the question unless it is part of
  a proper noun.
- The response must include the following oath statement.
- Do not repeat any previously generated questions.

Required Oath Statement:
"I will not use the word 'and' in the question unless it is part of
a proper noun. I will also ensure the question remains concise."
Dataset Format
Both datasets are provided as Excel files (.xlsx) with the following columns:

Retrieval Dataset
question: the generated user query

context: the patent text segment(s) that support the answer

answer: the ground-truth answer extracted from the context

patent_id: the source patent identifier

Segmentation Dataset
question: the generated question

references: a JSON string containing a list of fragments, each with content, start_chunk, and end_chunk

patent_id: the source patent identifier (optional)

Usage
You can load the datasets directly using common data analysis tools:

python
import pandas as pd

# Load retrieval dataset
retrieval_df = pd.read_excel('path/to/retrieval_dataset.xlsx')

# Load segmentation dataset
segmentation_df = pd.read_excel('path/to/segmentation_dataset.xlsx')
For segmentation, you may need to parse the references column:

python
import json
segmentation_df['references'] = segmentation_df['references'].apply(json.loads)
