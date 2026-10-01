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


- Frontend base: http://localhost:3000
- Flask API: http://localhost:5000

## Configure MongoDB

Create a file named `.env` in the repository root. Never commit this file.

For MongoDB Atlas:

1. Confirm you have access to the existing Atlas project and cluster.
2. Add your current IP address under **Network Access** if it is not already listed.
3. Use an existing MongoDB database user.
4. Select **Connect > Drivers > Node.js** and copy the connection string.
5. Put the connection string in `.env`, replacing the username and password placeholders:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/myapp?retryWrites=true&w=majority
```

### Test the MongoDB connection

From the repository root, run:

```powershell
node db.js
```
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
