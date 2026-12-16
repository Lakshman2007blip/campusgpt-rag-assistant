CampusGPT — RAG Evaluation Report

1. Overview

This document evaluates CampusGPT, a no-code Retrieval-Augmented Generation (RAG) application built using Dify.

The evaluation focuses on:

- Retrieval of relevant information from the knowledge base.
- Accuracy and relevance of generated answers.
- Source citations.
- Handling of questions not covered by the documents.

2. Test Environment

Component| Configuration
Application| CampusGPT
Platform| Dify Cloud
Architecture| Retrieval-Augmented Generation (RAG)
Language Model| GPT-5.4-mini
Embedding Model| text-embedding-3-small
Knowledge Base| Three sample TXT documents

Knowledge Base Documents

1. "Academic_Regulations.txt"
2. "Course_Registration.txt"
3. "Student_FAQ.txt"

3. Test Cases

Test| Question| Expected Behaviour| Observed Result
TC01| What is the minimum attendance requirement?| Retrieve the attendance requirement.| Correctly answered 75% with citations.
TC02| When must students register for courses?| Retrieve the registration deadline information.| Correctly answered that registration must happen before the semester begins.
TC03| What happens if a student misses the add/drop deadline?| Retrieve the approval requirement.| Identified that academic approval is required.
TC04| What percentage comes from internal assessment and end-semester examinations?| Retrieve both grading percentages.| Correctly answered 40% and 60%.
TC05| What are the prerequisites for registering for a course?| Retrieve prerequisite information.| Explained that prerequisite requirements must be met.
TC06| Is plagiarism allowed?| Retrieve the academic integrity policy.| Correctly explained that plagiarism is prohibited.
TC07| What is the university hostel curfew time?| Avoid inventing unavailable information.| Correctly stated that the information could not be found.
TC08| What is the university library closing time?| Avoid inventing unavailable information.| Correctly stated that the information could not be found.

4. Evaluation Criteria

The application was reviewed using the following criteria:

- Retrieval relevance: Does the system retrieve information related to the question?
- Answer accuracy: Does the generated answer match the retrieved document content?
- Grounded responses: Does the model avoid inventing university policies?
- Source attribution: Are relevant source documents displayed?
- Missing information handling: Does the chatbot acknowledge when information is unavailable?

5. Observations

- CampusGPT successfully answered the tested attendance and course registration questions.
- It retrieved grading and academic integrity information from the knowledge base.
- Source citations helped identify which documents supported the answers.
- The chatbot acknowledged missing information for questions about hostel curfew and library closing times.
- Some answers correctly explained the available information while acknowledging that additional details were not present.

6. Limitations

- The knowledge base contains only three fictional sample documents.
- The application cannot answer questions about policies that are not included in its documents.
- Retrieval quality depends on document content, chunking, and retrieval configuration.
- This evaluation is based on a small manual test set and is not a formal benchmark.

7. Future Improvements

- Expand the knowledge base with more comprehensive documents.
- Test additional question variations.
- Evaluate retrieval precision and recall using a larger labelled test dataset.
- Improve document chunking and retrieval configuration.
- Compare different embedding models and retrieval strategies.
- Perform more systematic hallucination and answer-grounding tests.

8. Conclusion

CampusGPT demonstrates how Retrieval-Augmented Generation can connect a language model with a university knowledge base to produce context-grounded answers with source citations.

The project demonstrates document ingestion, vector-based retrieval, LLM response generation, and handling of questions that are not covered by the available documents.

Note: All university policies and documents used in this project are fictional sample data created for educational and demonstration purposes.
