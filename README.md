# Adaptive Workflow Decision Engine (AWDE)

## 📌 Overview

The Adaptive Workflow Decision Engine (AWDE) is a configurable and resilient workflow system designed to process business decisions dynamically using rule-based logic and structured workflows.

This system simulates real-world enterprise workflows such as:

* Loan Approval
* Claim Processing
* Employee Onboarding
* Vendor Approval

---

## 🚀 Key Features

* 🔹 Configurable workflows using JSON
* 🔹 Dynamic rule evaluation engine
* 🔹 Workflow state management
* 🔹 Retry and failure handling mechanism
* 🔹 Idempotent request handling
* 🔹 Detailed audit logging with timestamps
* 🔹 Explainable decision outputs

---

## 🧠 System Architecture

The system follows a modular architecture:

1. **Input Layer**

   * Accepts structured input data

2. **Rule Engine**

   * Evaluates conditions dynamically from configuration

3. **Workflow Engine**

   * Handles state transitions (approve/reject/manual)

4. **Audit Logger**

   * Stores decision traces and execution history

---

## ⚙️ Project Structure

```
awde-system/
│
├── app/
│   ├── rule_engine.py
│   ├── workflow_engine.py
│   ├── utils.py
│
├── config/
│   ├── rules.json
│   ├── workflow.json
│
├── logs/
│   └── audit.log
│
├── tests/
│   └── test_cases.py
│
├── main.py
├── requirements.txt
```

---

## ▶️ How to Run

### Run main workflow:

```
python main.py
```

### Run test cases:

```
python tests/test_cases.py
```

---

## 🧪 Example Output

```
{
  "request_id": "...",
  "final_state": "approved",
  "audit_log": [...]
}
```

---

## 📊 Design Decisions

* Configuration-driven design enables flexibility without code changes
* Separation of concerns ensures modular architecture
* Retry mechanism improves system resilience
* Audit logging ensures transparency and explainability

---

## 🔮 Future Enhancements

* REST API using FastAPI
* Database integration (PostgreSQL/MongoDB)
* UI Dashboard for workflow visualization
* Advanced rule parsing engine

---

## 🏁 Conclusion

AWDE demonstrates a scalable, configurable, and resilient approach to workflow decision systems, suitable for real-world enterprise applications.
