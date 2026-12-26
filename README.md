# After-Hours Cleaning Robot
### CS453 – Artificial Intelligence Project

**Student Name:** مؤيد اتيم الجعيدي  
**Student ID:** 09231196  
**Course:** CS453 – Artificial Intelligence  

---

## About the Project

The After-Hours Cleaning Robot is an Artificial Intelligence project that simulates an intelligent cleaning robot operating inside a university building after working hours.

The robot is designed to navigate between rooms, find suitable routes, and complete cleaning tasks. The project also explores how data analysis and machine learning can help predict possible delays in cleaning missions.

It combines search algorithms, data preprocessing, and machine learning in one practical AI application.

## Project Goals

- Design and simulate an intelligent cleaning robot.
- Represent the building environment as a graph.
- Find suitable routes using AI search algorithms.
- Prepare and analyze cleaning mission data.
- Build machine learning models to predict mission delays.
- Compare model performance and select the most suitable classifier.

---

## Project Phases

### Phase 1: Intelligent Agent and Search Algorithms

This phase focuses on designing the cleaning robot and simulating its environment.

It includes:

- PEAS analysis.
- Environment and state representation.
- Legal actions and transition model.
- Goal test and path costs.
- Robot simulation.
- Breadth-First Search (BFS).
- A* Search.

**Search Results:**

| Algorithm | Route | Movements |
|---|---|---:|
| BFS | S → A → D | 2 |
| A* | S → A → D | 2 |

The final state is `('D', True)`, indicating that the robot reached the target room and completed the cleaning task.

### Phase 2: Mission Data Preparation

This phase focuses on preparing synthetic cleaning mission data for machine learning.

The main tasks include:

- Inspecting the dataset.
- Identifying missing and duplicate values.
- Handling invalid measurements.
- Normalizing categorical values.
- Converting data into suitable formats.
- Splitting the dataset.
- Visualizing the prepared data.

**Dataset Summary:**

| Dataset | Records |
|---|---:|
| Training | 70 |
| Validation | 15 |
| Test | 15 |
| Total | 100 |

The test data are kept separate from the development process.

### Phase 3: Machine Learning Classification

This phase develops a classification system to predict whether a cleaning mission will be delayed.

The dataset contains 600 synthetic mission records.

**Input Features:**

- `route_moves`
- `workload_count`
- `service_effort`
- `busy_period`

**Target Variable:**

- `delayed`

The `mission_id` column is excluded from the model inputs.

**Dataset Split:**

| Dataset | Records |
|---|---:|
| Training | 360 |
| Validation | 120 |
| Reserved Test | 120 |
| Total | 600 |

**Models Evaluated:**

1. Dummy Classifier (Constant-no baseline).
2. Decision Tree – Maximum Depth 1.
3. Decision Tree – Maximum Depth 3.
4. K-Nearest Neighbors – K=1.
5. K-Nearest Neighbors – K=5.

**Validation Results:**

| Model | Validation Accuracy |
|---|---:|
| Constant-no baseline | 60.00% |
| Decision Tree – Depth 1 | 70.00% |
| KNN – K=5 | 69.17% |
| Decision Tree – Depth 3 | 70.00% |
| KNN – K=1 | 69.17% |

The selected model is **Decision Tree – Depth 1**, achieving 70.00% validation accuracy.

The selected classifier is also tested on three newly designed mission scenarios to examine its predictions.

*Note: The dataset is synthetic, and validation accuracy does not guarantee real-world performance. The reserved test partition is not used for model selection.*

---

## Repository Structure

```text
Maoyed-Al-Jaidi_Artificial-Intelligence-Project/
│
├── README.md
│
├── project.ipynb
│
├── phase2_data.ipynb
│
└── phase3_classifier.ipynb
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| Jupyter Notebook | Interactive development |
| Google Colab | Notebook execution |
| NumPy | Numerical operations |
| Pandas | Data processing |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning |

Additional Python standard libraries include:

- `collections`
- `heapq`
- `copy`
- `pathlib`
- `hashlib`
- `base64`
- `zlib`

---

## Installation and Setup

The project can be executed using Google Colab or a local Python environment.

### Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Open the required notebook.
3. Run the notebook cells from top to bottom.

### Local Environment

Clone the repository:

```bash
git clone https://github.com/maoyed/Maoyed-Al-Jaidi_Artificial-Intelligence-Project.git
```

Navigate to the project directory:

```bash
cd Maoyed-Al-Jaidi_Artificial-Intelligence-Project
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

---

## Execution Order

For the complete project workflow, run the notebooks in this order:

**1. Phase 1 – Search Algorithms**

`project.ipynb`

**2. Phase 2 – Data Preparation**

`phase2_data.ipynb`

**3. Phase 3 – Machine Learning Classification**

`phase3_classifier.ipynb`

Restart the kernel and run all cells before final verification to ensure that the notebook outputs are consistent.

---

## Data and Evaluation

The project uses synthetic mission datasets rather than real operational cleaning robot records.

Separate training, validation, and test partitions are maintained to support a proper development and evaluation workflow.

Model selection in Phase 3 is based on validation accuracy. The reserved test partition is kept separate from model development.

---

## References

- [CS453 AI Project Starter Repository](https://github.com/AliElzaileek/cs453-ai-project-starter)
- [AIMA Python Repository](https://github.com/aimacode/aima-python)
- Russell, S., & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach*, 4th Edition. Pearson.

## AI Assistance

AI assistance was used to support code review, explain programming concepts, and improve project documentation. The project implementation and outputs were reviewed as part of the development process.

---

## Author

**Student:** مؤيد اتيم الجعيدي  
**Student ID:** 09231196  
**Course:** CS453 – Artificial Intelligence  
**Project Title:** After-Hours Cleaning Robot

---

*CS453 – Artificial Intelligence Project*
