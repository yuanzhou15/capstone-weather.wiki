# Documentation and HOW-TOs:

## Managing python/anaconda versions:
Here's a great tutorial on how to install multiple python/anaconda versions:  
[Managing Python](https://conda.io/docs/user-guide/tasks/manage-python.html)

## Libraries and Tools:
- Python2
- Anaconda
- Tensorflow-gpu 1.4.0 or 1.4.1  (requires CUDA-enabled GPU and Python 3.5+)
- netCDF4
- gmaps
- pygrib

## Working with the data:
The main interface for working with the datasets (Radar, Satellite, etc..)
is implemented in src.[wdata.py](https://github.com/yuanzhou15/capstone-weather/blob/master/src/wdata.py)

### How to use/import the src module:
done differently depending on where the file is and whether it's a .py or .ipynb file:

cap-weath <br>
  ├── .gitignore <br>
  ├── README.md <br>
  ├── example1.py <br>
  ├── notebook1.ipynb <br>
  ├── src <br>
  │ &nbsp;&nbsp;&nbsp;&nbsp;├── \_\_init__.py <br>
  │ &nbsp;&nbsp;&nbsp;&nbsp;└── wdata.py <br>
  ├── siblingdir <br>
  │ &nbsp;&nbsp;&nbsp;&nbsp; ├── \_\_init__.py <br>
  │ &nbsp;&nbsp;&nbsp;&nbsp; ├── notebook2.ipynb <br>
  │ &nbsp;&nbsp;&nbsp;&nbsp; └── example2.py <br>


#### example1.py and notebook1.py:
```python
from src import wdata
```

#### notebook2.ipynb:
```python
import os, sys
nb_dir = os.path.split(os.getcwd())[0]
if nb_dir not in sys.path: sys.path.append(nb_dir)
from src import wdata
```

#### example2.py:
```python
import os, sys
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
from src import wdata
```

# Running pix2pix
Assuming you have tensorflow installed:  
1. create the directory structure that will host the input and output of pix2pix  
2. extract A and B images from our datasets. sample code here  
3. run preprocessing script  
4. run training script  
5. run testing script to see how unseen data perform  
6. (optional) run tesnorboard on train_out for helpful statistics and visualizations  
