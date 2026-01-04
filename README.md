<<<<<<< HEAD
# Smart Agriculture & Forestry – Full Stack Console (with Auth)

This project is a **modern end-to-end web application** for managing farms, plots,
sensors, readings and alerts, with:

- Full CRUD for all entities
- Smart analytics (irrigation recommendation + fire-risk assessment)
- **Real backend authentication** (register, login, logout, current user)
- AWS-style console UI with green agriculture & forestry theme
- Charts (Recharts) and map (React-Leaflet + OpenStreetMap)

## 1. Tech stack

- **Backend:** FastAPI (Python), SQLite, SQLAlchemy
- **Frontend:** React + Vite + React Router
- **Charts:** Recharts
- **Map:** React-Leaflet
- **Custom domain library:** `smart_agri_forest` (irrigation + fire risk)
- **Auth:** Users table + session tokens stored in DB, validated by backend

## 2. Backend – setup & run

1. Open a terminal and go to the backend folder:

   ```bash
   cd backend
   ```

2. (Optional but recommended) Create a virtual environment:

   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   # source venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the API:

   ```bash
   uvicorn app.main:app --reload
   ```

   The API will be available at: **http://localhost:8000**

   Useful endpoints:

   - Root health: `GET /`
   - Auth:
     - `POST /auth/register`
     - `POST /auth/login`
     - `POST /auth/logout`
     - `GET /auth/me`
   - CRUD:
     - `/farms`, `/plots`, `/sensors`, `/readings`, `/alerts`
   - Analytics:
     - `GET /analytics/plots/{plot_id}/status`

   A local SQLite database file `smart_agro_forest.db` will be created in the
   backend folder automatically.

## 3. Frontend – setup & run

1. Open a **new terminal** and go to the frontend folder:

   ```bash
   cd frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Run the dev server:

   ```bash
   npm run dev
   ```

   Vite will show a URL like:

   - **http://localhost:5173**

4. Open that URL in your browser.

## 4. Using authentication (Login / Register / Logout)

1. When you open the app, you will see the **Landing page** with two modes:

   - **Login**
   - **Register**

2. To create a new user:

   - Switch to **Register**
   - Fill in: name, email, password
   - Click **"Register & Login"**
   - The frontend calls:
     - `POST /auth/register` to create the user
     - `POST /auth/login` to obtain a session token
   - The token is stored in `localStorage` and sent in the `Authorization: Bearer ...`
     header on all subsequent API calls.

3. To sign in with an existing user:

   - Use **Login** mode
   - Enter email + password
   - Click **Login**

4. After login:

   - You are redirected to the console.
   - The top-right of the top bar shows:
     - Online status chip
     - Your **name and email**
     - A **Logout** button

5. To logout:

   - Click **Logout** in the top bar.
   - The frontend calls `POST /auth/logout`, clears the token locally,
     and returns you to the Landing page.

All CRUD and analytics endpoints require a valid token; unauthenticated calls
receive `401 Not authenticated` errors.

## 5. Working with the console

Once logged in:

- **Dashboard**
  - Summary cards: farms, plots, sensors, alerts
  - Trend chart: moisture / temperature / humidity
  - Latest alerts list

- **Data Management**
  - Full CRUD tables + forms for:
    - Farms
    - Plots
    - Sensors
    - Readings
    - Alerts
  - Each table row has **Edit** and **Delete** actions.

- **Analytics & Map**
  - Select a plot and click **Get Status**:
    - Calls backend analytics using the `smart_agri_forest` library
    - Returns avg moisture / temperature / humidity
    - Irrigation recommendation
    - Fire-risk (for forestry plots with tree species)
  - Per-plot time series chart for readings
  - Interactive map with approximate farm markers

This project can be used directly for your cloud platform assignment and can
be adapted for deployment on a public cloud (API Gateway/Lambda or container,
static hosting for the frontend, managed DB, etc.).
=======
# Smart Cloud Property Manager

A simple end-to-end **Smart Property Management** web application with:

- User **registration** and **login**
- Blue **cloud-themed UI**
- Full **CRUD operations** for properties
- **Image upload** support for property photos
- SQLite database (via SQLAlchemy)

Built with **Flask** so you can easily run it locally or deploy it to AWS (e.g. Elastic Beanstalk).

---

## 1. Features

- Register a new user account and log in securely (hashed passwords).
- Create, view, update, and delete properties.
- Each property has:
  - Title
  - Description
  - Address
  - City
  - Monthly rent (validated to be positive)
  - Status (Available / Occupied / Under Maintenance)
  - Optional image (stored under `static/uploads/`)
- Clean blue **cloud UI** using Bootstrap and custom CSS.

---

## 2. Project Structure

```text
cloud_property_app/
├── app.py
├── requirements.txt
├── README.md
├── property_app.db        # created at first run
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   ├── index.html
│   ├── property_form.html
│   └── property_detail.html
└── static/
    ├── css/
    │   └── style.css
    ├── uploads/
    └── img/
```

---

## 3. How to run locally

1. **Create and activate a virtual environment** (recommended):

```bash
cd cloud_property_app
python -m venv venv
source venv/bin/activate       # on macOS / Linux
# venv\Scripts\activate        # on Windows
```

2. **Install dependencies**:

```bash
pip install -r requirements.txt
```

3. **Initialize the database**:

```bash
flask --app app.py init-db
```

(or run the app once, which will also create tables automatically.)

4. **Run the development server**:

```bash
flask --app app.py run
```

By default the app runs on:

> http://127.0.0.1:5000/

5. **Register a new user**, then log in and start adding properties.

> Uploaded images will be stored in `static/uploads/`.

---

## 4. Environment variables (optional for production)

For local testing, `SECRET_KEY` and the SQLite URL are hardcoded in `app.py`.

For production / AWS:

- Set environment variable `SECRET_KEY` and read it in `app.py`.
- Update `SQLALCHEMY_DATABASE_URI` to point to your RDS instance if you use MySQL/PostgreSQL.

---

## 5. Notes for AWS Deployment (Elastic Beanstalk)

- Zip the project contents (including `app.py`, `requirements.txt`, `templates`, `static`).
- Create a **Python** web server environment in Elastic Beanstalk.
- Upload the ZIP as your application version.
- Make sure the `static/uploads` directory exists (EB will create it if included in the ZIP).

This project is a good base for demonstrating:

- Cloud-hosted property management
- CRUD operations
- Input validation and secure password storage
- A nice blue cloud-themed UI
>>>>>>> 6be213fe0dfb9160adf40dce4a00a8cdbde2c817
