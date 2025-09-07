# Project Setup Instructions

## 1. Create Conda Environment
```
conda create --name your_environment_name python=3.8.x
```
## 2. Activate Conda Environment
```
conda activate your_environment_name
```
## 3. Install Python Packages
```
pip install -r requirements.txt
```
## 4. Run the Python Application
```
python app.py
```

## 5. Serve the Front End
Navigate to Views/Home/index.html.
Use a local server or a live-server extension to serve the front-end.

### Example using Python's HTTP server:
```
python -m http.server
```

### Example using live-server extension:
Install the extension if not already installed.
Navigate to the project directory in the terminal.
Run the following command:
live-server Views/Home/

## 6. Sample Run
Before running 
```
python app.py
```

Put in the database information in a .env file on the root directory and fill the correct values
```
DB_HOST=
DB_PORT=
DB_NAME=
DB_USER=root
DB_PASSWORD=
```



