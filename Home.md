Welcome to the PhySyncFirmata wiki!

# Linux User

## Perquisite software/packages needed
* **Python**
* **virtualenv**
* **git-core**  -> sudo apt-get install git-core 

## Video tutorial for steps

[![IMAGE ALT TEXT](http://img.youtube.com/vi/CIAQGnMN_Fk/0.jpg)](https://www.youtube.com/watch?v=CIAQGnMN_Fk "Video Title")

## To git clone the environment use following command
<pre>
git clone https://github.com/cedt/PhySyncBridge.git 

</pre>


**First time user**, go to the folder and initiate following command<pre>
pip3 install virtualenv

source PhySyncEnv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name=PhySyncEnv

pip install jupyter
</pre>
**Returning user**
<pre>
source PhySyncEnv/bin/activate

</pre>

### To run jupyter 
<pre>
jupyter notebook
</pre>

# Windows user
## Perquisite software/packages needed
* **[Python3](https://www.python.org/downloads/)**
* **[git](https://git-scm.com/)**
* **virtualenv** - pip3 install virtualenv
  
## To git clone the environment use following command
<pre>
git clone https://github.com/cedt/PhySyncBridge.git 

</pre>

**First time user**, go to the folder and initiate following command
<pre>
virtualenv PhySyncEnvWinPy3

source PhySyncEnvWinPy3/Scripts/activate

pip3 install ipykernel

pip3 install jupyter

python -m ipykernel install --user --name=PhySyncEnv
</pre>

**Returning user**
<pre>
source PhySyncEnvWinPy3/Scripts/activate
</pre>

### To run jupyter 
<pre>
jupyter notebook
</pre>
