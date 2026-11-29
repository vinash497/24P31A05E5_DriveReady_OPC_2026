# Curriculum Relevance Engine – LangGraph Workflow

## 1. Project Overview

The **Curriculum Relevance Engine** is an AI-powered workflow designed to make academic topics more meaningful by connecting syllabus concepts with real-world applications, career opportunities, and practical examples.

This project implements a basic workflow using **LangGraph**, **Python**, and **Groq LLM APIs**.

The workflow identifies the user's intent, routes the request to the appropriate node, and handles teacher approval before publishing AI-generated educational content.

## 2. Objectives

- Understand how to build workflows using LangGraph.
- Define shared workflow state using Python `TypedDict`.
- Implement intent classification using `Literal` types.
- Create multiple workflow nodes.
- Implement conditional routing.
- Visualize the workflow graph.
- Test different execution paths.
- Capture and save streamed workflow outputs.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| LangGraph | Workflow orchestration |
| LangChain | LLM integration |
| Groq API | AI model access |
| TypedDict | Workflow state definition |
| Mermaid | Workflow visualization |

## 4. Workflow Architecture

The application follows a state-based workflow.

### Main workflow

1. User submits a message.
2. Intent classifier identifies the request.
3. The workflow routes the request based on its intent.
4. The corresponding node processes the request.
5. If educational content is generated, it goes through teacher review.
6. Based on the teacher's decision, the content is approved, revised, rejected, or kept pending.

### Intent categories

- `generate_content` – Generate educational content for a syllabus topic.
- `student_question` – Answer a student's question using verified content.
- `impact_report` – Generate a summary of student engagement data.
- `unknown` – Handle unsupported requests.

### Teacher decision categories

- `approve` – Approve and publish the content.
- `edit` – Revise the generated content.
- `reject` – Reject the generated content.
- `pending` – Wait for teacher approval.

## 5. Workflow Nodes

| Node | Responsibility |
|---|---|
| classify | Classifies the user's intent |
| generate_content | Generates educational content |
| teacher_review | Processes the teacher's decision |
| publish_content | Publishes approved content |
| revise_content | Revises content using teacher feedback |
| reject_content | Rejects generated content |
| await_teacher | Keeps content pending approval |
| student_question | Answers questions using verified content |
| impact_report | Summarizes student engagement data |
| fallback | Handles unsupported requests |

## 6. Conditional Routing

The workflow uses two conditional routing stages.

**First conditional edge – Intent routing**

The classifier directs the request to one of four paths:

- Generate educational content
- Answer student questions
- Generate impact reports
- Fallback response

**Second conditional edge – Teacher decision routing**

After content generation, the teacher's decision determines the next node:

- Approve → Publish content
- Edit → Revise content
- Reject → Reject content
- Pending → Await teacher approval

This ensures AI-generated educational content is not automatically published as verified content.

## 7. Workflow State

The workflow uses a shared state defined with Python `TypedDict`.

Important state fields include:

- `user_message`
- `subject`
- `topic`
- `syllabus_text`
- `intent`
- `content_draft`
- `teacher_decision`
- `teacher_feedback`
- `verified`
- `verified_content`
- `impact_data`
- `response`

The state is passed between nodes, allowing each node to access the information required for its task.

## 8. Workflow Visualization

The LangGraph workflow is visualized using Mermaid.

The graph can be generated in Google Colab using:

```python
from IPython.display import Image, display

print(app.get_graph().draw_mermaid())

display(
    Image(app.get_graph().draw_mermaid_png())
)
```

The generated graph helps verify the connections between nodes and conditional routing paths.

## 9. Testing and Results

Seven test cases were prepared to validate the workflow.

| Test Case | Description | Expected Verification |
|---|---|---|
| 1. Approval | Teacher approves generated content | True |
| 2. Edit | Teacher requests modifications | False |
| 3. Reject | Teacher rejects generated content | False |
| 4. Pending | Content waits for teacher approval | False |
| 5. Student Question | Student asks about a topic | False |
| 6. Impact Report | User requests an engagement report | False |
| 7. Fallback | User submits an unsupported request | False |

### Test result

The approval verification test passed.

The approval path returned `verified = True`, while the other six paths returned `verified = False`.

The workflow also supports collecting streamed node updates for inspection and saving the test results in JSON format.

## 10. Saving Streamed Outputs

The test results can be exported as a JSON file.

```python
import json

filename = "/content/curriculum_workflow_streams.json"

with open(filename, "w", encoding="utf-8") as file:
    json.dump(
        all_results,
        file,
        indent=4,
        ensure_ascii=False,
        default=str
    )
```

Download the generated file:

```python
from google.colab import files

files.download(filename)
```

## 11. How to Run the Project

1. Open the Google Colab notebook.
2. Install the required packages:

```python
%pip install -qU langgraph langchain-groq langchain-core pydantic
```

3. Add your Groq API key to Google Colab Secrets using the name `GROQ_API_KEY`.
4. Load the API key securely from Colab Secrets.
5. Initialize the Groq chat model.
6. Define the workflow state using `TypedDict`.
7. Implement the classifier, workflow nodes, and routing functions.
8. Build and compile the LangGraph workflow.
9. Visualize the graph.
10. Execute the seven test cases and save the streamed outputs.

## 12. Key Learnings

Through this assignment, I learned:

- How state management works in LangGraph.
- How to define structured workflow states.
- How to classify user requests using an LLM.
- How to create and connect workflow nodes.
- How conditional edges control workflow execution.
- How to handle multiple decision paths.
- How to visualize and test a LangGraph application.
- How to capture streamed execution results.

## 13. Future Improvements

- Implement actual human-in-the-loop approval using LangGraph interrupts and state persistence.
- Store teacher-approved content in a database.
- Add authentication and role-based access for teachers and students.
- Connect the workflow to official syllabus documents.
- Add regional examples and practical learning resources.
- Track student engagement using real application data.
- Add a frontend using React and a backend using FastAPI.

## 14. Conclusion

This assignment demonstrates how LangGraph can be used to build a structured, state-driven AI workflow.

The Curriculum Relevance Engine demonstrates intent classification, conditional routing, content generation, teacher review, and multiple execution paths.

It provides a foundation for building a more complete teacher-first educational platform.
