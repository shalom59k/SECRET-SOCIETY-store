**# -------------------------------------------------
#  Marketing Dashboard + Restricted Admin Area
# -------------------------------------------------
import os
from datetime import datetime

from flask import Flask, render_template, request, redirect, url_for, flash
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager, UserMixin, login_user, login_required, logout_user, current_user
from werkzeug.security import generate_password_hash, check_password_hash
from wtforms import StringField, PasswordField, SubmitField, IntegerField
from wtforms.validators import DataRequired, Email, Length, NumberRange
from flask_wtf import FlaskForm

# --------------------------------------------------------------
# 1. APP SETUP
# --------------------------------------------------------------
app = Flask(__name__)
app.config["SECRET_KEY"] = os.getenv("SECRET_KEY", "dev-secret-key-change-in-prod")
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///marketing.db"
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False

db = SQLAlchemy(app)
login_manager = LoginManager(app)
login_manager.login_view = "login"

# --------------------------------------------------------------
# 2. DB MODELS
# --------------------------------------------------------------
class User(UserMixin, db.Model):
    """Simple user model with email, password hash and a role."""
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password_hash = db.Column(db.String(128), nullable=False)
    role = db.Column(db.String(20), default="editor")  # "admin" or "editor"

    def set_password(self, password):
        self.password_hash = generate_password_hash(password)

    def check_password(self, password):
        return check_password_hash(self.password_hash, password)

    def __repr__(self):
        return f"<User {self.email}>"

class Campaign(db.Model):
    """Simple marketing campaign – just a name, budget and status."""
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(120), nullable=False)
    budget = db.Column(db.Integer, nullable=False, default=0)
    status = db.Column(db.String(20), default="draft")  # draft, active, paused
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

# --------------------------------------------------------------
# 3. FLASK-LOGIN USER LOADER
# --------------------------------------------------------------
@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

# --------------------------------------------------------------
# 4. FORMS
# --------------------------------------------------------------
class LoginForm(FlaskForm):
    email = StringField("Email", validators=[DataRequired(), Email()])
    password = PasswordField("Password", validators=[DataRequired()])
    submit = SubmitField("Log In")

class CampaignForm(FlaskForm):
    name = StringField("Campaign Name", validators=[DataRequired(), Length(max=120)])
    budget = IntegerField("Budget (USD)", validators=[DataRequired(), NumberRange(min=0)])
    status = StringField("Status", validators=[DataRequired(), Length(max=20)])
    submit = SubmitField("Create Campaign")

# --------------------------------------------------------------
# 5. HELPERS – ACCESS CONTROL DECORATOR
# --------------------------------------------------------------
def allowed_users(*allowed_emails):
    """
    Decorator that limits a route to users whose email is in *allowed_emails*.
    Example usage: @allowed_users("alice@example.com", "bob@example.com")
    """
    def decorator(f):
        def wrapped(*args, **kwargs):
            if not current_user.is_authenticated:
                flash("Please log in first.", "warning")
                return redirect(url_for("login"))
            if allowed_emails and current_user.email not in allowed_emails:
                flash("You are not allowed to view this page.", "danger")
                return redirect(url_for("dashboard"))
            return f(*args, **kwargs)
        wrapped.__name__ = f.__name__
        return wrapped
    return decorator

# --------------------------------------------------------------
# 6. ROUTES – MARKETING (PUBLIC) AREA
# --------------------------------------------------------------
@app.route("/")
def index():
    """Landing page – just a link to the dashboard."""
    return render_template("index.html")

@app.route("/dashboard")
def dashboard():
    """Public marketing dashboard – shows fake metrics."""
    # In a real app you would pull these from a DB or analytics service.
    metrics = {
        "visitors": 124_500,
        "leads": 3_200,
        "conversions": 812,
    }
    campaigns = Campaign.query.order_by(Campaign.created_at.desc()).limit(5).all()
    return render_template("dashboard.html", metrics=metrics, campaigns=campaigns)

@app.route("/campaign/new", methods=["GET", "POST"])
def new_campaign():
    """Anyone can create a campaign (public form)."""
    form = CampaignForm()
    if form.validate_on_submit():
        camp = Campaign(
            name=form.name.data,
            budget=form.budget.data,
            status=form.status.data,
        )
        db.session.add(camp)
        db.session.commit()
        flash("Campaign created!", "success")
        return redirect(url_for("dashboard"))
    return render_template("create_campaign.html", form=form)

# --------------------------------------------------------------
# 7. ROUTES – ADMIN (RESTRICTED) AREA
# --------------------------------------------------------------
@app.route("/admin")
@login_required
def admin_panel():
    """Admin-only page – only logged‑in users can see some data."""
    # You could also restrict by role: if current_user.role != "admin": …
    campaigns = Campaign.query.all()
    return render_template("admin_panel.html", campaigns=campaigns)

@app.route("/admin/delete/<int:cid>", methods=["POST"])
@login_required
def delete_campaign(cid):
    """Delete a campaign – only logged‑in users can do this."""
    camp = Campaign.query.get_or_404(cid)
    db.session.delete(camp)
    db.session.commit()
    flash("Campaign deleted.", "info")
    return redirect(url_for("admin_panel"))

# --------------------------------------------------------------
# 8. ROUTES – AUTH
# --------------------------------------------------------------
@app.route("/login", methods=["GET", "POST"])
def login():
    if current_user.is_authenticated:
        return redirect(url_for("dashboard"))
    form = LoginForm()
    if form.validate_on_submit():
        user = User.query.filter_by(email=form.email.data).first()
        if user and user.check_password(form.password.data):
            login_user(user)
            flash("Logged in!", "success")
            next_page = request.args.get("next")
            return redirect(next_page or url_for("dashboard"))
        else:
            flash("Invalid email or password.", "danger")
    return render_template("login.html", form=form)

@app.route("/logout")
@login_required
def logout():
    logout_user()
    flash("Logged out.", "info")
    return redirect(url_for("index"))

# --------------------------------------------------------------
# 9. TEMPLATES (inline for a single‑file demo)
# --------------------------------------------------------------
# Real code would use separate .html files in a templates/ folder.
# Below is a *very* minimal set of Jinja2 templates that you can drop
# in a `templates/` folder. They are just enough to make the app run.

templates = {
    "base.html": """<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{% block title %}Marketing App{% endblock %}</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
</head>
<body>
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container">
    <a class="navbar-brand" href="{{ url_for('index') }}">MarketingApp</a>
    <div class="navbar-nav ms-auto">
      {% if current_user.is_authenticated %}
        <a class="nav‑link" href="{{ url_for('dashboard') }}">Dashboard</a>
        <a class="nav‑link" href="{{ url_for('admin_panel') }}">Admin</a>
        <a class="nav‑link" href="{{ url_for('logout') }}">Logout ({{ current_user.email }})</a>
      {% else %}
        <a class="nav‑link" href="{{ url_for('login') }}">Login</a>
      {% endif %}
    </div>
  </div>
</nav>
<div class="container mt-4">
  {% with messages = get_flashed_messages(with_categories=true) %}
    {% if messages %}
      {% for category, message in messages %}
        <div class="alert alert‑{{ category }}">{{ message }}</div>
      {% endfor %}
    {% endif %}
  {% endwith %}
  {% block content %}{% endblock %}
</div>
</body>
</html>""",

    "index.html": """{% extends "base.html" %}
{% block title %}Home{% endblock %}
{% block content %}
<div class="p-5 mb-4 bg-light rounded‑3">
  <h1 class="display‑5 fw‑bold">Welcome to the Marketing App</h1>
  <p class="col‑md‑8 fs‑4">Create campaigns, track metrics, and manage everything from a single dashboard.</p>
  <a href="{{ url_for('dashboard') }}" class="btn btn‑primary btn‑lg">Go to Dashboard</a>
</div>
{% endblock %}""",

    "dashboard.html": """{% extends "base.html" %}
{% block title %}Dashboard{% endblock %}
{% block content %}
<h2>Marketing Overview</h2>
<div class="row mt-3">
  <div class="col‑md‑4">
    <div class="card text‑white bg‑primary mb‑3">
      <div class="card‑header">Visitors</div>
      <div class="card‑body">
        <h5 class="card‑title">{{ metrics.visitors|int|commas }}</h5>
      </div>
    </div>
  </div>
  <div class="col‑md‑4">
    <div class="card text‑white bg‑success mb‑3">
      <div class="card‑header">Leads</div>
      <div class="card‑body">
        <h5 class="card‑title">{{ metrics.leads|int|commas }}</h5>
      </div>
    </div>
  </div>
  <div class="col‑md‑4">
    <div class="card text‑white bg‑warning mb‑3">
      <div class="card‑header">Conversions</div>
      <div class="card‑body">
        <h5 class="card‑title">{{ metrics.conversions|int|commas }}</h5>
      </div>
    </div>
  </div>
</div>

<h3 class="mt‑4">Recent Campaigns</h3>
<table class="table table‑striped">
  <thead><tr><th>Name</th><th>Budget</th><th>Status</th><th>Created</th></tr></thead>
  <tbody>
  {% for camp in campaigns %}
    <tr>
      <td>{{ camp.name }}</td>
      <td>${{ camp.budget|int|commas }}</td>
      <td>{{ camp.status }}</td>
      <td>{{ camp.created_at.strftime('%Y‑%m‑%d') }}</td>
    </tr>
  {% else %}
    <tr><td colspan="4">No campaigns yet.</td></tr>
  {% endfor %}
  </tbody>
</table>
<a href="{{ url_for('new_campaign') }}" class="btn btn‑success">New Campaign</a>
{% endblock %}""",

    "create_campaign.html": """{% extends "base.html" %}
{% block title %}Create Campaign{% endblock %}
{% block content %}
<h2>Create a New Campaign</h2>
<form method="post">{{ form.hidden_tag() }}
  <div class="mb‑3">{{ form.name.label(class="form‑label") }} {{ form.name(class="form‑control") }}</div>
  <div class="mb‑3">{{ form.budget.label(class="form‑label") }} {{ form.budget(class="form‑control") }}</div>
  <div class="mb‑3">{{ form.status.label(class="form‑label") }} {{ form.status(class="form‑control") }}</div>
  {{ form.submit(class="btn btn‑primary") }}
</form>
{% endblock %}""",

    "admin_panel.html": """{% extends "base.html" %}
{% block title %}Admin Panel{% endblock %}
{% block content %}
<h2>Admin Panel</h2>
<p>Only logged‑in users can see this page.</p>
<table class="table table‑bordered">
  <thead><tr><th>ID</th><th>Name</th><th>Budget</th><th>Status</th><th>Action</th></tr></thead>
  <tbody>
  {% for camp in campaigns %}
    <tr>
      <td>{{ camp.id }}</td>
      <td>{{ camp.name }}</td>
      <td>${{ camp.budget|int|commas }}</td>
      <td>{{ camp.status }}</td>
      <td>
        <form action="{{ url_for('delete_campaign', cid=camp.id) }}" method="post">
          <button type="submit" class="btn btn‑danger btn‑sm">Delete</button>
        </form>
      </td>
    </tr>
  {% else %}
    <tr><td colspan="5">No campaigns to manage.</td></tr>
  {% endfor %}
  </tbody>
</table>
{% endblock %}""",

    "login.html": """{% extends "base.html" %}
{% block title %}Login{% endblock %}
{% block content %}
<h2>Login</h2>
<form method="post">{{ form.hidden_tag() }}
  <div class="mb‑3">{{ form.email.label(class="form‑label") }} {{ form.email(class="form‑control") }}</div>
  <div class="mb‑3">{{ form.password.label(class="form‑label") }} {{ form.password(class="form‑control") }}</div>
  {{ form.submit(class="btn btn‑primary") }}
</form>
{% endblock %}""",
}

# --------------------------------------------------------------
# 10. TEMPLATES HELPER – INJECT A “commas” FILTER
# --------------------------------------------------------------
def add_commas_filter(s):
    """Turn an integer into a string with commas, e.g. 1200 -> 1,200."""
    return f"{int(s):,}"

app.jinja_env.filters["commas"] = add_commas_filter

# --------------------------------------------------------------
# 11. INIT DB & A DEFAULT USER
# --------------------------------------------------------------
with app.app_context():
    db.create_all()
    if not User.query.filter_by(email="admin@example.com").first():
        admin = User(email="admin@example.com", role="admin")
        admin.set_password("admin123")
        db.session.add(admin)
        db.session.commit()
        print("Created default admin user: admin@example.com / admin123")

# --------------------------------------------------------------
# 12. RUN
# --------------------------------------------------------------
if __name__ == "__main__":
    # For development only – use a proper WSGI server in production.
    app.run(debug=True)**
