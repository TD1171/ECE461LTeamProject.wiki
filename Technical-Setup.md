# Technical Setup

## Requirements

- Node.js 18 or newer with npm
- Python 3.10 or newer
- MongoDB (doesn't setup yet)

## Install

From the root, install the backend packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r server/requirements.txt
```

Install the frontend packages:

```bash
cd client
npm install
cd ..
```

## Run the App

Start Flask from the repository root:

```bash
source .venv/bin/activate
python server/app.py
```

In another terminal, start React:

```bash
cd client
npm start
```


Open [http://localhost:3000/hardware](http://localhost:3000/hardware). React sends API requests to Flask at `http://localhost:5000`.

## Data



## Test

Run backend tests from the root:

```bash
pytest server/tests
```

Verify the React production build:

```bash
cd client
npm run build
```
