Task 3: Templates and Dynamic Content Description: Learn to use templates to create dynamic web pages. What you'll learn: ● What templates are and why we use them ● How to use Jinja2 templating engine ● How to pass data from Python to HTML ● How to create reusable template components Steps to perform: 1. Create templates folder 2. Make base template with common elements 3. Create child templates that extend base template 4. Pass dynamic data from Flask to templates Example: base.html (template): html
<!DOCTYPE html>
<html>
<head>
<title>{% block title %}My Website{% endblock %}</title>
</head>
<body>
<nav>
<a href="/">Home</a> |
<a href="/about">About</a>
</nav>
{% block content %}{% endblock %}
</body> </html>
index.html (template extending base): html
{% extends "base.html" %}
{% block title %}Home Page{% endblock %}
{% block content %}
<h1>Welcome, {{ username }}!</h1>
<p>Today is {{ date }}</p>
<ul>
{% for item in items %}
<li>{{ item }}</li>
{% endfor %}
</ul>
{% endblock %}
Flask app:
python
from flask import Flask, render_template
from datetime import datetime
app = Flask(__name__)
@app.route('/')
def home():
return render_template('index.html',
username="John",
date=datetime.now().strftime("%Y-%m-%d"),
items=['Apple', 'Banana', 'Orange'])
Expected Outcome: A website with consistent layout and dynamic content that changes
based on data from Python.
