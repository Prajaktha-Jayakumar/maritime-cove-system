# Maritime Chain-of-Verification (CoVe) System

A local AI verification tool that validates vessel berthing capabilities by cross-referencing **Ollama LLM** reasoning with the **NGA World Port Index (Pub 150)**.

##  The Concept: Chain-of-Verification (CoVe)
This project solves the "Hallucination" problem in LLMs. When asked if a massive ship can fit in a specific port, standard AI often guesses. This system forces the AI to:
1. Generate an initial baseline (Guess).
2. Extract Vessel and Port entities.
3. Query a local database (`UpdatedPub150.csv`) for hard numerical facts.
4. Provide a **Verified Report** based on physics (Draft vs. Depth).

##  Technical Stack
- **LLM:** Ollama (Local Execution)
- **Data:** NGA World Port Index (Pub 150)
- **Logic:** Python / Pandas / LangChain

##  How to Run
1. Install [Ollama](https://ollama.com).
2. Pull your model: `ollama pull llama3`.
3. Install dependencies: `pip install -r requirements.txt`.
4. Run the Jupyter Notebook to verify berthing safety.

##  Data Sources
To keep this repository lightweight, the large database files are not included. You can download the required data from the following official sources:

1. **NGA World Port Index (Pub 150):** The primary source for global port characteristics and depths.  
   https://www.kaggle.com/datasets/mexwell/world-port-index?resource=download
2. **Vessel Tracking Database:** The `tracking_db.csv` used in this project contains vessel specific specifications (Draft, Length, Beam).  
   https://www.kaggle.com/datasets/bobaaayoung/container-ship-data-collection

> **Setup Note:** Once downloaded, place these files in the root directory of the project to ensure the Jupyter Notebook runs correctly.