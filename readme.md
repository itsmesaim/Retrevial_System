> **Note**: To view this file in a properly rendered format:
> - In **VS Code**, right-click on the file and select **Open Preview**.
> - Alternatively, press `Ctrl+Shift+V` (or `Cmd+Shift+V` on Mac) to toggle the Markdown Preview mode.


# **Retrieval System**

## **1. Workflow of the Project**
This project processes a set of documents and queries to generate a ranked list of relevant documents for each query based on the **Vector Space Model**. The project workflow is as follows:

1. **Document Preprocessing**:
   - Reads all input documents.
   - Cleans, tokenizes, removes stopwords, and applies lemmatization to the text.
   - Generates the **TF-IDF Matrix** for document representation.
   - Constructs an **Inverted Index** for term-document mapping.

2. **Query Handling**:
   - Reads and preprocesses all queries using the same pipeline as the documents.
   - Converts queries into vector representations using the TF-IDF matrix vocabulary.

3. **Similarity Calculation**:
   - Calculates cosine similarity between each query vector and all document vectors.
   - Ranks documents based on their similarity scores.

4. **Output Generation**:
   - For each query, outputs the top 10 most relevant documents with their cosine similarity scores and titles.
   - Excludes documents with a similarity score of `0.0000`.

---

## **2. Getting Started on a New Device**

### **Step 1: Create the Virtual Environment**
1.  Open a terminal or command prompt and navigate to the project directory.

2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```

3. Activate the virtual Environment
    - For Windows 
    ```bash
    venv\Scripts\activate
    ```
    - For Mac/Linux
    ```bash
    source venv/bin/activate
    ```
### **Step 2: Install Dependencies**
1.  Once the virtual environment is activated, install all the required libraries:
    ```bash
    pip install -r requirements.txt
    ```

### **Step 3: Download spacy Language Model**
1. Install the spacy English language model required for text processing:
     ```bash
    python -m spacy download en_core_web_sm
    ```

### **Step 4: After creating and activating the virtual environment**
1. Install Jupyter and ipykernel:
      ```bash
      pip install jupyter ipykernel
      ```

2. Add the environment to Jupyter:
      ```bash
      python -m ipykernel install --user --name=venv --display-name "Python (venv)"
      ```
3. Launch the jupyter Notebook:
    ```bash
     jupyter notebook
     ```
### **Step 5:Selecting the Kernel in Jupyter Notebook**

When running the notebooks, you need to ensure that the correct kernel (associated with your virtual environment) is selected. Follow these steps:

#### **Step 1: Open the Notebook**
1. Open the `preprocess.ipynb` or `query.ipynb` file in **VS Code** or Jupyter Notebook.

#### **Step 2: Select the Kernel**
1. At the top-right corner of the notebook, click the **Kernel Selector Dropdown**.
2. Choose the kernel associated with your virtual environment:
   - It will appear as:
     ```
     Python (venv)
     ```
   - If you don’t see this, ensure the kernel is registered using:
     ```bash
     python -m ipykernel install --user --name=venv --display-name "Python (venv)"
     ```

#### **Step 3: Save the Notebook**
1. After selecting the correct kernel, save the notebook by pressing `Ctrl+S` (or `Cmd+S` on Mac).
2. This ensures the kernel metadata is stored in the notebook.

---

#### **Troubleshooting**
If the correct kernel doesn’t appear:
1. Ensure you have installed the `ipykernel` library in the virtual environment:
   ```bash
   pip install ipykernel
   ```
2. Register the kernel again:
    ```bash
    python -m ipykernel install --user --name=venv --display-name "Python (venv)"
    ```
3. Restart Jupyter Notebook or VS Code.


## **3. Changing Input and Query Files**

### **Input Document File**
1. To use a new document file, Replace the file at ../docs/IRW1.txt with a new document file.
2. Ensure the document file follows the format:
    ``` bash
    ********************************************
    Document ID 
    TITLE 
    TEXT
    ********************************************
    ```

- Each document must begin with `********************************************`.
- Follow this with the document ID, title, and content.

### **Query File**
1. To use a new query file, replace the `IR1_Queries.txt` file in the `../docs/` folder.
2. Ensure the query file separates each query using the `##` pattern. Example:
    ```bash
    Query 1: 1 text ## 
    Query 2: 2 text ##
    ```


### **File Paths**
1. By default, the application looks for:
- Documents at `../docs/IRW1.txt`.
- Queries at `../docs/IR1_Queries.txt`.
2. If you want to change these paths:
- Update the `query_file` and `document_file` variables in the notebooks:
  - `preprocess.ipynb`: Update document path.
  - `query.ipynb`: Update query path.


## **4. Running the Project**

### **Part 1: Preprocessing**
1. Navigate to the `engine/src` folder where the preprocessing notebook (`preprocess.ipynb`) is located.
2. Open the notebook in Jupyter Notebook or VS Code.
3. Run all the cells sequentially to:
   - Preprocess the input documents.
   - Generate the **TF-IDF Matrix** and **Inverted Index**.
4. Outputs:
   - `../output/tfidf_matrix.csv`: A TF-IDF matrix representing the documents.
   - `../output/inverted_index.txt`: A text file mapping terms to document IDs.

---

### **Part 2: Query Processing**
1. Navigate to the `engine/src` folder where the query notebook (`query.ipynb`) is located.
2. Open the notebook in Jupyter Notebook or VS Code.
3. Run all the cells sequentially to:
   - Process the queries.
   - Compute similarity scores and rank documents for each query.
4. Outputs:
   - `../output/query_results.txt`: A ranked list of documents for each query, including cosine similarity scores.

---

## **5. Libraries Used**

| **Library**      | **Purpose**                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| `pandas`         | For managing and processing tabular data, such as TF-IDF matrices.         |
| `numpy`          | For efficient numerical operations, such as vector creation.               |
| `scikit-learn`   | For constructing the TF-IDF matrix and calculating cosine similarity.       |
| `nltk`           | For stopword removal during preprocessing.                                 |
| `spacy`          | For tokenization and lemmatization with the `en_core_web_sm` model.        |
| `os` (built-in)  | For dynamically handling file and folder paths.                            |

## **6. Output Files**

The application generates the following output files:

| **File**                      | **Description**                                                 |
|-------------------------------|-----------------------------------------------------------------|
| `../output/tfidf_matrix.csv`  | A matrix representing term-document weights (TF-IDF) used for similarity calculations. |
| `../output/inverted_index.txt`| A mapping of terms to document IDs for fast lookup of terms across documents. |
| `../output/query_results.txt` | A ranked list of relevant documents for each query, including cosine similarity scores and document titles. |

### **Details of Output Files**
1. **TF-IDF Matrix (`tfidf_matrix.csv`)**:
   - Contains the term-document matrix weighted by TF-IDF.
   - Each row represents a document, and each column represents a term.
   - Values in the matrix represent the TF-IDF score for a term in a document.

2. **Inverted Index (`inverted_index.txt`)**:
   - Maps each term in the documents to the IDs of documents where it occurs.
   - Example:
     ```
     library: 1, 4, 7
     science: 2, 3, 8
     ```

3. **Query Results (`query_results.txt`)**:
   - Contains ranked results for each query.
   - Includes the following details:
     - Query ID and text.
     - Top 10 ranked documents with:
       - Document ID
       - Cosine similarity score
       - Document title
   - Example:
     ```
     Query 1: Library science
     Ranked Documents:
     Rank | Document ID | Cosine Similarity | Title
     -------------------------------------------------
      1   | 1057  | 0.2522            | SOCIALIST LIBRARY SERVICES IN THE GDR.
      2   | 495   | 0.2111            | CONTEMPORARY DEVELOPMENTS IN LIBRARIANSHIP IN THE PEOPLE'S REPUBLIC OF CHINA
      ...
     ```                                                  

### **Location of Output Files**
- All output files are saved in the `../output/` directory.
- Ensure that this directory exists before running the notebooks. If the directory does not exist, the notebooks will create it automatically.

---

## **7. Function Descriptions**

This section provides an overview of all major functions used in the project. Functions are grouped based on their role in the workflow: Preprocessing, Query Handling, and Utility Functions.

---

### **Preprocessing Functions**

#### `clean_text(text)`
- **Purpose**: Removes punctuation, special characters, and extra spaces from input text.
- **Inputs**:
  - `text` (str): The raw text to be cleaned.
- **Outputs**:
  - A cleaned string with unnecessary characters removed.

#### `preprocess_text(text)`
- **Purpose**: Tokenizes the text, removes stopwords, and applies lemmatization to normalize the input text.
- **Steps**:
  1. Cleans the text using `clean_text`.
  2. Tokenizes the cleaned text into individual words.
  3. Removes stopwords using the `nltk` library.
  4. Applies lemmatization using the `spacy` library.
- **Inputs**:
  - `text` (str): The raw text to preprocess.
- **Outputs**:
  - A list of processed tokens.

#### `build_inverted_index(processed_documents)`
- **Purpose**: Constructs an inverted index mapping terms to document IDs.
- **Inputs**:
  - `processed_documents` (dict): A dictionary where keys are document IDs and values are lists of tokens.
- **Outputs**:
  - A dictionary mapping terms to the IDs of documents where they appear.
- **Example Output**:
  ```json
  {
    "library": [1, 3, 5],
    "science": [2, 4]
  }
### **Query Handling Functions**

#### `clean_query(query)`
- **Purpose**: Prepares a query for processing by cleaning, tokenizing, and applying lemmatization.
- **Steps**:
  1. Cleans the query text using `clean_text`.
  2. Tokenizes and removes stopwords.
  3. Applies lemmatization using the same pipeline as documents.
- **Inputs**:
  - `query` (str): The raw query text.
- **Outputs**:
  - A list of cleaned and lemmatized tokens.

#### `compute_cosine_similarity(query_vector, tfidf_matrix)`
- **Purpose**: Calculates cosine similarity between the query vector and all document vectors in the TF-IDF matrix.
- **Inputs**:
  - `query_vector` (numpy array): The vectorized representation of the query.
  - `tfidf_matrix` (pandas DataFrame): The TF-IDF matrix representing the documents.
- **Outputs**:
  - A list of tuples where each tuple contains:
    - `document_id` (int): The ID of the document.
    - `similarity_score` (float): The cosine similarity score.

#### `rank_documents(similarity_scores)`
- **Purpose**: Sorts documents based on their similarity scores in descending order and assigns ranks.
- **Inputs**:
  - `similarity_scores` (list): A list of tuples containing document IDs and their scores.
- **Outputs**:
  - A ranked list of documents.

---

### **Utility Functions**

#### `save_results(results, output_file)`
- **Purpose**: Saves the query results, including ranked documents, cosine similarity scores, and titles, to an output file.
- **Inputs**:
  - `results` (list): A list of query results, each containing:
    - Query ID
    - Query text
    - Ranked documents
  - `output_file` (str): The path to save the results.
- **Outputs**:
  - A text file containing the ranked results.

#### `load_tfidf_matrix_and_titles(tfidf_path, titles_path)`
- **Purpose**: Loads the precomputed TF-IDF matrix and document titles into memory for query processing.
- **Inputs**:
  - `tfidf_path` (str): Path to the TF-IDF matrix file.
  - `titles_path` (str): Path to the document titles file.
- **Outputs**:
  - `tfidf_matrix` (pandas DataFrame): The TF-IDF representation of documents.
  - `titles` (dict): A dictionary mapping document IDs to their titles.

---

### **Function Workflow**

#### **Preprocessing Workflow**:
- `clean_text` → `preprocess_text` → `build_inverted_index`
  - Creates TF-IDF matrix and inverted index.

#### **Query Workflow**:
- `clean_query` → `compute_cosine_similarity` → `rank_documents` → `save_results`
  - Processes queries, ranks documents, and generates output.
