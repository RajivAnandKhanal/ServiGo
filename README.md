# ServiGo

## 3rd Semester Project – Kathmandu University Computer Engineering

ServiGo is a web-based platform that connects users with local service providers such as plumbers, electricians, tutors, and other skilled professionals.

The platform allows users to:

- Search for service providers by category or location.
- View ratings and customer reviews.
- Find trusted professionals.
- Book services directly through the platform.

ServiGo aims to simplify access to reliable local services and streamline the process of finding and hiring skilled professionals.

---

## Project Developers

| Name               | GitHub                                                  |
| ------------------ | ------------------------------------------------------- |
| Rajiv Anand Khanal | [RajivAnandKhanal](https://github.com/RajivAnandKhanal) |
| Nawaraj Pathak     | [navraj11-ku](https://github.com/navraj11-ku)           |
| Sudip Bayalkoti    | [Sudiip49](https://github.com/Sudiip49)                 |
| Vipraja Dahal      | [viprajadahal](https://github.com/viprajadahal)         |
| Bandana Gyawali    | [bg3529](https://github.com/bg3529)                     |

---

## Technology Stack

- **Framework:** Django
- **Programming Language:** Python 3.x
- **Database:** PostgreSQL
- **Package Manager:** pip
- **Environment:** Local development

---

## System Requirements

Make sure the following tools are installed:

- Python 3.x
- pip (Python package manager)
- Git
- Python virtual environment (`venv`)
- PostgreSQL

Verify your installations:

```bash
python3 --version
pip --version
git --version
```

---

## Local Development Setup

### 1. Clone the Repository

```bash
git clone git@github.com:RajivAnandKhanal/ServiGo.git
cd ServiGo
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 3. Activate the Virtual Environment

**Linux / macOS:**

```bash
source venv/bin/activate
```

**Windows:**

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Database

Make sure PostgreSQL is installed and running.

Configure your database credentials in the Django settings or environment variables, as required by the project.

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

Open the following URL in your browser:

```text
http://127.0.0.1:8000/
```

---

## Project Purpose

This project was developed as part of the 3rd Semester Computer Engineering curriculum at Kathmandu University.

Its primary goal is to provide a convenient and accessible platform for connecting customers with reliable local service providers.

---

## License

This project is developed for academic and educational purposes. But licensed under [MIT-LICENSE](./LICENSE)
