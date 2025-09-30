# Docker Example for Classification

This repository contains two Jupyter notebooks related to **classification** and **recommendation** tasks.  
Additionally, it includes a `Dockerfile` that sets up the required environment to run these notebooks.

## Repository Contents

- **Dockerfile** – Defines the environment setup with:
  - Python (a stable version)
  - Required compilers and dependencies
  - Jupyter Notebook server for running the notebooks

- **requirements.txt** – Contains all necessary Python libraries for machine learning, including:
  - `pandas`
  - `jupyter`
  - `scikit-learn`
  - `xgboost`
  - `surprise`

- **Notebooks**:
  - `ExampleIris.ipynb` – Example notebook for classification using the Iris dataset.
  - `Recommender.ipynb` – Example notebook demonstrating a recommendation system.

## Usage

To build and run the Docker container:

1. Build the Docker image:
   ```bash
   sudo docker build . -t class
   ```

2. Run the container:
   ```bash
   sudo docker run -it -p 8888:8888 class
   ```

3. Access Jupyter Notebook in your browser at:
   ```
   http://localhost:8888
   ```

---

With this setup, you can directly experiment with machine learning workflows inside the container without worrying about local dependencies.
