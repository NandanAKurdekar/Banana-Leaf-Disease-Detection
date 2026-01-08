# Detection-and-Prevention-of-Banana-Leaf-Disease


Dataset Link: @https://drive.google.com/drive/folders/1ok5ONBi2ReaTY949re7_wGenHhvQWARz?usp=sharing


Ouput of Prediction:
![alt text](https://github.com/SibPrasad/Detection-and-Prevention-of-Banana-Leaf-Disease/blob/main/Outputs/Screenshot%20(1979).png)

---

## How to run 

### Prerequisites
- **Python 3.8+** and **pip** installed
- Recommended: create a virtual environment

### Quick setup (Windows PowerShell)
```powershell
# from project root
python -m venv venv
# activate the venv
venv\Scripts\Activate.ps1
# install dependencies (if a requirements.txt is not provided)
pip install tensorflow keras flask werkzeug gevent numpy pillow
# OR, if a requirements.txt exists:
# pip install -r requirements.txt
```

### Prepare the model
- Ensure the model file `Deployment using flask/BananaLeaf_classifier.h5` exists in the repo.
- Open `Deployment using flask/myapp.py` and change the model load path to a relative path (recommended):
```python
model = load_model("BananaLeaf_classifier.h5")
```
Save the file.

### Run the Flask app
```powershell
cd "Deployment using flask"
python myapp.py
```
Open `http://127.0.0.1:5000/` in your browser and upload a leaf image to test.

### Run the notebook (optional)
```powershell
jupyter notebook "Banana leaf disease detection .ipynb"
```

### Troubleshooting 
- If you see a model load error, verify the model path in `myapp.py` and that the `.h5` file exists.
- If port 5000 is already in use, run your app on a different port or stop the process using that port.
- If you see image/PIL errors, install Pillow: `pip install pillow`.

---

If you'd like, I can add a `requirements.txt` and make the `myapp.py` model path relative for you — tell me and I’ll do it.
![alt text](https://github.com/SibPrasad/Detection-and-Prevention-of-Banana-Leaf-Disease/blob/main/Outputs/Screenshot%20(1980).png)
![alt text](https://github.com/SibPrasad/Detection-and-Prevention-of-Banana-Leaf-Disease/blob/main/Outputs/Screenshot%20(1982).png)

# Python
__pycache__/
*.pyc
*.pyo
*.pyd

# Virtual env
venv/
.env

# IDEs
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

# Large model (optional)
Deployment using flask/BananaLeaf_classifier.h5
