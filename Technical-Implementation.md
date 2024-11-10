# Repository structure
The project is organised into the distinct subgroups with their respective folders to ensure modularity and clarity. It adheres to the common practice of separating data from actual scripts by separating them into the _**data**_ and _**src**_ folder.
# Setup instructions
1. Prerequisites: 
* Python 3.9+: Ensure Python is installed if running locally outside of Docker.
2. Cloning the Repository
* Clone the repository from GitHub:
> `git clone https://github.com/jonleewh/dsa3101-project.git`
3. Building the docker image (WIP)
4. Running the Docker Container (WIP)
# Dependency management
* Install Requirements: If not using Docker, install dependencies manually
> ` pip install -r requirements.txt`
# Preparation
Before running specific scripts, ensure that all necessary data files are present in the appropriate data folders under each group. 
If running Jupyter notebooks, launch them in Docker (or locally if set up) to ensure compatibility with the dependencies listed in requirements.txt.
# Code style guide adherence
The code follows PEP 8 standards for Python code style, ensuring readability and consistency. 

Below are the main conventions followed across the project:

1. Indentation: 4 spaces per indentation level.
2. Naming Conventions:
* Variables and Functions: Use snake_case.
* Classes: Use CamelCase.
3. Docstrings: Each function and class is documented with a docstring explaining its purpose, input parameters, and return values.
4. Comments: Inline comments are used to clarify complex code sections.

