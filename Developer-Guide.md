## Getting Started
1. Install Anaconda ([Reference](https://docs.anaconda.com/anaconda/install/))
2. Create a minimal-empty Python environment:
- ```conda create --name dsg python=3.8.5```
- ```source activate dsg```. Note that ```dsg``` is just a name. You may choose differently. The rest of the documentation assumes you named the environment ```dsg```.
3. Install [NodeJS](https://anaconda.org/conda-forge/nodejs) for React:
- ```conda install -c conda-forge nodejs```
4. Add the local environment variables to your ```.bash_profile``` (Called System Variables on Windows). **Contact development team**
5. Clone the repository. Don’t forget to checkout to the ```develop``` branch. Checkout from ```develop``` to a new branch if implementing new features. 
- ```git clone https://github.com/MaksimEkin/data-structures-game.git```
6. Install the libraries needed by the project using the ```requirements.txt``` located at the root directory of the project file you cloned (make sure you are on ```dsg```).
- ```pip install -r requirements.txt```


## Adding new Features
#### Git Flow
If you install any new library to your virtual Python environment (```dsg```) that is used in this project, add it to the ```requirements.txt``` file so that Heroku can install it upon deployment, and other members can also install it. 
- ```conda env list``` (```*``` should be next to ```dsg```).
- ```pip list --format=freeze > requirements.txt```
- ```git add requirements.txt```
- ```git commit -m “Added a library called x to the project to do y.”```
- ```git push``` (to the branch that you are working on right now).

When the development of the new feature is completed a merge request to develop can be submitted. Each pull request will trigger an automatic deployment on Heroku for testing. You will be able to see under the pull request if the deployment passes successfully or if fails. After the new feature is reviewed, it will go through a second review when merging from ```develop``` to ```master```. ```master``` branch is automatically deployed to Heroku; therefore, must ensure that the deployment test passes and the deployed test is viewed before merging. 

- ```develop``` branch is protected and requires 2 reviews for merging.
- ```master``` branch is the default branch and it is also protected and requires 4 reviews for merging. Only ```develop``` can be merged to ```master``` and hot-fixes for emergency situations. 

#### Environment Variables
If you include a new environment variable during development, please remember to include it on Heroku, and note it on the development team's Google Drive for other project members to use. Note that some values on Heroku for these variables will be different than your local machine. For instance, in Heroku ```DEBUG_VALUE=False``` while on local it is ```True```. Environment variables allow us to not have sensitive information out on GitHub such as secret keys. Also, it allows us to set variables that depend on the system the project is running on, such as the ```DEBUG_VALUE``` we have discussed.

#### Adding a new Data structure