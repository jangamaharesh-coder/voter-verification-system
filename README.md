# voter-verification-system
AI-Based Voter Verification Using Fingerprint Authentication and Risk Assessment
AI-Based Voter Verification System
An AI-assisted voter verification prototype that combines fingerprint matching, behavioral risk assessment, fallback OTP authentication, and tamper-evident audit records. The project is implemented with a React frontend, Django REST API, Python machine-learning components, and PostgreSQL.
Important: This repository is an academic/research prototype. It is not an officially approved election system and must not be used to make real-world voter eligibility decisions. Use synthetic or otherwise authorized test data only. Do not commit real voter information, biometric images/templates, OTPs, passwords, database credentials, or secret keys.

Key Features
- Fingerprint matching: Fingerprint image processing and feature matching using OpenCV ORB descriptors and a Brute-Force matcher with Hamming distance.
- Behavioral risk assessment: An XGBoost classifier estimates account-takeover risk from login context such as country, region, city, ASN, browser, operating system, device type, login success, attack-IP indicator, and login timestamp.
- Risk-aware verification: The backend combines verification information and risk results to support verification outcomes and review/fallback flows.
- Fallback authentication: OTP request and OTP verification endpoints support an alternative authentication flow.
- Audit records: PostgreSQL audit records store previous and current SHA-256 hashes to support tamper-evidence checks.
- Admin and user interfaces: React pages provide user verification/profile/history flows and administrative dashboards, review, risk-monitoring, voter, verification, and blockchain views.
Technology Stack
Area	Technologies
Frontend	React, JavaScript, Vite, React Router, Axios, Lucide React
Backend	Python, Django, Django REST Framework
Machine learning	XGBoost, pandas, NumPy, scikit-learn-compatible preprocessing
Fingerprint processing	OpenCV (ORB, BFMatcher)
Database	PostgreSQL, psycopg2
Audit integrity	SHA-256 hashing


Project Structure
voter-verification-system-clean-main/
├── backend/                  # Django project settings and URL configuration
├── behavioral_risk/          # Behavioral data preparation and model-training scripts
├── fingerprint/              # Fingerprint processing, matching and evaluation scripts
│   └── results/              # Fingerprint evaluation output files
├── verification_api/         # Django API, models, serializers and services
│   └── ml_models/             # Saved XGBoost model and preprocessing configuration
├── voter-frontend/           # React + Vite application
├── blockchain_audit.py       # SHA-256-linked audit record script
└── manage.py                 # Django management entry point
Requirements
Install the following before running the project:
- Python 3.10 or later (use a version supported by the installed Django and ML packages)
- Node.js and npm
- PostgreSQL
- Git
Python packages used by the backend and ML scripts include Django, Django REST Framework, django-cors-headers, psycopg2-binary, pandas, NumPy, XGBoost, and OpenCV. Install any additional packages required by the scripts you plan to run.
Setup and Run
The commands below assume that you have cloned the repository and opened a terminal in the repository's root directory.
1. Clone the repository
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd voter-verification-system-clean-main
Replace the URL with your GitHub repository URL. If GitHub places the files directly in the repository root, you may not need the cd command shown above.
2. Configure PostgreSQL
Create a PostgreSQL database named:
CREATE DATABASE voter_verification_db;
The Django settings currently expect a PostgreSQL server on localhost:5432, with database name voter_verification_db and database user postgres.

Set the database password and Django secret key as environment variables before starting Django. Do not put real credentials in source code or commit them to GitHub.

Windows PowerShell example:
$env:DB_PASSWORD="your_postgresql_password"
$env:DJANGO_SECRET_KEY="replace_with_a_long_random_secret_key"
Use your own local values. These variables apply only to the current PowerShell session.
Database schema note: The voter, verification, and blockchain audit Django models are configured with managed = False. Django migrations therefore do not create those tables. The project expects the corresponding PostgreSQL tables (voters, verification, and blockchain_audit) to exist with the columns defined in verification_api/models.py. Configure the schema using your project database setup before testing the API.

3. Set up the Python backend
Windows PowerShell:
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install django djangorestframework django-cors-headers psycopg2-binary pandas numpy xgboost opencv-python
Start the Django development server:
python manage.py check
python manage.py runserver
The backend will normally be available at:
http://127.0.0.1:8000/
4. Set up the React frontend
Open a second terminal:
cd voter-frontend
npm install
npm run dev
Vite will display the local frontend URL in the terminal. The configured Django CORS origins include http://localhost:5173 and http://127.0.0.1:5173.

To create a production frontend build:
npm run build
API Endpoints
The Django API is registered under /api/.
Endpoint	Purpose
GET /api/status/	API status
GET /api/voters/	Voter listing
GET /api/verifications/	Verification records
GET /api/verifications/<verification_id>/	Verification detail
GET /api/blockchain/	Blockchain audit records
POST /api/verify/	Voter verification flow
POST /api/fallback/request-otp/	Request fallback OTP
POST /api/fallback/verify-otp/	Verify fallback OTP
GET /api/dashboard/summary/	Dashboard summary
GET /api/blockchain/validate/	Validate audit chain


Check verification_api/urls.py and verification_api/views.py for the request formats, response fields, and HTTP methods used by each endpoint.
Machine-Learning Model
The backend loads the saved XGBoost classifier and its configuration from verification_api/ml_models/:
- xgb_final.json — trained XGBoost model
- model_config.json — model configuration, including the decision threshold
- preprocessor_portable.json — categorical and numerical preprocessing configuration
The behavioral prediction service validates required login-context fields, derives time-based features from the login timestamp, preprocesses the input, and returns a behavioral risk score and high-risk indicator.

Training and data-preparation scripts are available in behavioral_risk/. Run those scripts only after reviewing their input paths, dataset requirements, and output locations.
Fingerprint Verification
Fingerprint-related source files are in fingerprint/. The matching implementation uses OpenCV ORB feature extraction and Hamming-distance matching. Evaluation scripts and result CSV files are available in fingerprint/results/.

The sample matching script refers to fingerprint image paths under fingerprint/dataset/. Dataset images are not included in this repository archive; provide an authorized dataset and update the paths as required before running those scripts.
Blockchain Audit
The audit component uses SHA-256 to link each audit record to the previous record's hash. The backend also exposes an endpoint for audit-chain validation. Review blockchain_audit.py before running it: the script contains example record identifiers and values and attempts to insert a record into the configured PostgreSQL database. It is not a general-purpose command-line audit utility.
Security and Research Notes
- This is a prototype for academic demonstration and research, not a production election platform.
- The current Django settings have DEBUG = True and an empty ALLOWED_HOSTS; configure both appropriately before any deployment.
- Use a strong, private DJANGO_SECRET_KEY and database password. Never upload .env files or credentials.
- Restrict database access and use authorized, non-sensitive test data.
- Review OTP delivery, authentication, authorization, rate limiting, logging, and biometric-data protection before any deployment.
- Model performance depends on the datasets and evaluation protocol. Do not interpret test results as proof of real-world election security or accuracy.
Future Improvements
Potential future work includes deployment hardening, stronger automated tests, secure biometric template handling, and evaluation with carefully governed datasets representative of the intended operating environment.

Author
Jangama Haresh/department of computer science and engineering/kalasalingam academy of research and education

