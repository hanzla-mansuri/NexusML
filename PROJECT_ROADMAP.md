# 🗺️ End-to-End Project Roadmap: Low-Code ML Workbench

## High-Level Project Overview

The objective of this project is to build a scalable, production-ready, interactive Machine Learning Workbench using Streamlit. The application lowers the barrier to entry for data science by allowing users to import data from multiple sources, automatically clean and encode it, visualize key data relationships, dynamically tune hyperparameters for popular machine learning models, and evaluate model performance side-by-side with clear visual metrics.

The project is structured across **5 distinct phases**, moving from initial setup and data ingestion all the way to a cloud-ready deployment.

```plaintext
[Phase 1: Ingestion & EDA] ──> [Phase 2: Model Tuning] ──> [Phase 3: Advanced Evaluation]
                                                                     │
[Phase 5: Cloud Deployment] <── [Phase 4: Session & Export] <────────┘
```

---

## 🛠️ Complete Feature Breakdown by Phase

---

### Phase 1: Environment Setup, Data Ingestion & EDA

This phase establishes the repository structure, brings data safely into the application, cleans it of anomalies, and provides immediate visual feedback on the data's health.

**Feature 1.1: Environment & Architecture Initialization**
> Setting up the project repository, Python virtual environment, dependencies (`requirements.txt`), and creating the modular file structure (`core/`, `app.py`).

**Feature 1.2: Hybrid Data Ingestor Engine**
> A UI component accepting local `.csv` file uploads or fetching raw datasets directly from a public URL string with robust error checking for faulty formats.

**Feature 1.3: Target Mapping & Interactive Feature Isolation**
> Reads the dataset schema instantly, prompting the user to select the Target ($Y$) variable via a dropdown while isolating remaining features ($X$) into numeric and text classifications behind the scenes.

**Feature 1.4: Automated Cleaning & Imputation Pipeline**
> A backend routine giving users choices on handling missing values (dropping rows vs. statistical mean/mode imputation) to ensure the data is mathematically complete.

**Feature 1.5: Smart Categorical Encoder**
> Detects text/string columns and transforms them seamlessly into numerical representations using automated encoding (like Label Encoding or One-Hot Encoding) so ML math logic doesn't crash.

**Feature 1.6: Exploratory Data Analysis (EDA) Panel**
> Renders a visual dashboard featuring high-level data health metrics (row/column tallies, missing counts), class distribution charts for the target variable, and a Seaborn correlation heatmap to check feature relationships.

---

### Phase 2: Core Machine Learning Engine & Hyperparameter UI

This phase connects the cleaned data to scikit-learn models and constructs the interactive control panel allowing users to tune algorithms manually.

**Feature 2.1: Model Router Factory**
> The core backend structural layer that instantiates the selected model out of 5 choices (Logistic Regression, Random Forest, SVM, Decision Tree, KNN) and safely maps user inputs to model arguments.

**Feature 2.2: Dynamic Hyperparameter Sidebar Workspace**
> An adaptive Streamlit sidebar UI that changes its sliders, dropdowns, and checkboxes depending on the selected model (e.g., displaying `n_estimators` for Random Forest but `C` and `kernel` for SVM).

**Feature 2.3: Data Splitting Engine**
> Provides an interactive slider letting users choose their Train/Test validation ratio (e.g., 80/20 or 70/30) and splits data cleanly before training begins.

**Feature 2.4: Execution & Training State Handlers**
> Controls model training execution via a "Train Model" action button, utilizing visual loading indicators (`st.spinner`) to manage the application state seamlessly while the model compiles.

---

### Phase 3: Advanced Evaluation & Visual Analytics

This phase translates raw prediction arrays into clear, readable graphics on the right side of the split-screen layout.

**Feature 3.1: Global Metric Cards Panel**
> Computes and renders primary evaluation metrics (Accuracy Score, Precision, Recall, and F1-Score) side-by-side using Streamlit's native summary metric components.

**Feature 3.2: Interactive Confusion Matrix Heatmap**
> Generates a visual, color-mapped confusion matrix plot using Matplotlib/Seaborn to help users quickly notice exactly where the model is misclassifying data.

**Feature 3.3: Detailed Classification Report Dataframe**
> Processes scikit-learn's text-based classification report matrix into a clean, searchable Streamlit data table, showing precision-recall breakdowns for every individual target class.

---

### Phase 4: Session Persistence & Model Exporting

This phase adds a "memory layer" to the workbench so users don't lose their progress and can save their final trained model for external use.

**Feature 4.1: Streamlit State Manager Cache**
> Utilizes `st.session_state` to store trained models and historical scores in memory, preventing the app from completely resetting or retraining when a user toggles minor UI buttons.

**Feature 4.2: Serialized Model Binary Exporter**
> Compiles the fully trained model pipeline into a downloadable file format (using `pickle` or `joblib`) and presents a direct "Download Model File (`.pkl`)" button in the UI.

---

### Phase 5: Containerization & Cloud Deployment

The final phase prepares the app for production, locking down dependencies and making it globally accessible over the internet.

**Feature 5.1: Docker Container Packaging**
> Writing a specialized `Dockerfile` that packages the application, Python version, system dependencies, and start commands into a lightweight virtual container.

**Feature 5.2: Streamlit Community Cloud / Cloud Platform Deployment**
> Configuration files (`.streamlit/config.toml`) and deployment scripts required to host the workbench permanently on public hosting services like Streamlit Community Cloud, Hugging Face Spaces, or Render/AWS.
