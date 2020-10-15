## Installation
1. Install Anaconda ([Reference](https://docs.anaconda.com/anaconda/install/))
2. Create a minimal-empty Python environment:
- ```conda create --name dsg python=3.8.5```
- ```source activate dsg```. Note that ```dsg``` is just a name. You may choose differently. The rest of the documentation assumes you named the environment ```dsg```.
3. Install [NodeJS](https://anaconda.org/conda-forge/nodejs) for React:
- ```conda install -c conda-forge nodejs```
4. Add the local environment variables to your ```.bash_profile``` (Called System Variables on Windows). **Contact the development team**
5. Clone the repository. Don’t forget to checkout to the ```develop``` branch. Checkout from ```develop``` to a new branch if implementing new features. 
- ```git clone https://github.com/MaksimEkin/data-structures-game.git```
6. Install the libraries needed by the project using the ```requirements.txt``` located at the root directory of the project file you cloned (make sure you are on ```dsg```).
- ```pip install -r requirements.txt```
7. Install the NodeJS libraries used by React
- ```npm install```
8. Run from the root directory of the project
- ```python manage.py runserver``` and visit ```http://127.0.0.1:8000```