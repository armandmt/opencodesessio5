---
description: Answer every question in rag-tests.json with the local RAG and check the cited pages
agent: consulta
---
# /rag-test — check the local RAG against known answers

These are the test questions, with the file and the pages where each answer is:

!`node -e "console.log(require('fs').readFileSync('rag-tests.json','utf8'))"`

For each question, one at a time:
1. Answer it following your normal rules: search the local RAG, quote and cite.
2. Compare the pages you cited with the expected pages. PASS if at least one cited page of the expected file is in the expected list. If "file" is null, PASS only if you answered that the documents do not contain the answer.

Do not use the expected pages to search or to answer: they are only for checking.

At the end print a table with: question, expected pages, cited pages, PASS or FAIL. Then one line with the total: "N of M passed".
