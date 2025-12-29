# Django and Python Technical Paper

---

## Table of Contents
1. [Command to Open Django Shell](#command-to-open-django-shell)
2. [Recursion in Python](#recursion-in-python)
3. [Global Keyword in Python](#global-keyword-in-python)
4. [Creating New Records Using Django ORM](#creating-new-records-using-django-orm)
5. [What is a Django App](#what-is-a-django-app)
6. [What is INSTALLED_APPS](#what-is-installed_apps)
7. [Difference Between null=True and blank=True](#difference-between-nulltrue-and-blanktrue)
8. [Django Signals](#django-signals)
9. [QuerySet](#queryset)
10. [select_related vs prefetch_related](#selectrelated-vs-prefetchrelated)

---

## Command to Open Django Shell

The Django shell is an interactive Python shell pre-configured with your Django project's settings and models loaded.

To open Django shell, use the command:
```bash
python manage.py shell
```

**Real-life Example:** When debugging complex ORM queries or testing model relationships, developers use Django shell to interact with database models directly without creating a full web interface.

---

## Recursion in Python

Recursion is a programming technique where a function calls itself to solve a problem by breaking it down into smaller subproblems.

The function must have a base case to stop the recursion and prevent infinite loops, making it a powerful tool for solving hierarchical problems.

**Real-life Example:** Calculating factorial of a number. The factorial of 5 (5!) = 5 × 4 × 3 × 2 × 1 = 120.
```python
def factorial(n):
    if n == 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))  # Output: 120
```

---

## Global Keyword in Python

The `global` keyword allows you to modify a variable outside the current scope, typically used inside functions to access and modify global variables.

Without `global`, Python treats assignment operations as creating local variables, preventing modification of global scope variables.

**Real-life Example:** Managing a global counter in a game to track the number of moves made across different functions.
```python
moves = 0

def make_move():
    global moves
    moves += 1
    print(f"Total moves: {moves}")

make_move()  # Output: Total moves: 1
make_move()  # Output: Total moves: 2
```

---

## Creating New Records Using Django ORM

Django ORM provides several methods to create new database records, with `Model.objects.create()` being the most direct approach.

You can also create instances using `Model()` constructor and then save them, which allows for more complex object creation scenarios.

**Real-life Example:** Creating a new user account in an e-commerce application.
```python
# Method 1: Direct creation
user = User.objects.create(
    username="john_doe",
    email="john@example.com",
    first_name="John",
    last_name="Doe"
)

# Method 2: Using constructor and save
user = User(username="jane_doe", email="jane@example.com")
user.set_password("secure_password")
user.save()
```

---

## What is a Django App

A Django app is a self-contained module that encapsulates models, views, templates, and other components for a specific functionality.

Apps are designed to be reusable across different Django projects, promoting code organization and modular development practices.

**Real-life Example:** A "blog" app that handles all blog-related functionality (Post model, blog views, blog templates) can be reused in multiple projects like a personal website, company site, or news portal.

---

## What is INSTALLED_APPS

`INSTALLED_APPS` is a Django setting that contains a list of all applications enabled in your Django project.

This setting tells Django which apps to load, ensuring their models, signals, and other components are properly initialized.

**Real-life Example:** In a social media project, you might have:
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'social_auth',      # Custom authentication app
    'user_profiles',    # Custom user management app
    'posts',            # Custom social posts app
]
```

---

## Difference Between null=True and blank=True

`null=True` controls database-level behavior, allowing database fields to store NULL values, while `blank=True` controls form-level validation.

`null=True` affects how data is stored in the database, whereas `blank=True` affects form validation and admin interface behavior.

**Real-life Example:** For a user's middle name field:
- `null=True, blank=False`: Database allows NULL, but forms require input
- `null=False, blank=True`: Database doesn't allow NULL, but forms can be empty
- `null=True, blank=True`: Both database and forms allow empty values

---

## Django Signals

Django signals are a implementation of the observer pattern that allow decoupled applications to get notified when certain actions occur elsewhere in the application.

They enable loose coupling between different parts of your application by allowing certain actions to trigger functions automatically.

**Real-life Example:** Automatically creating a user profile whenever a new user registers.
```python
from django.db.models.signals import post_save
from django.dispatch import receiver

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)
```

---

## QuerySet

A QuerySet is Django's way of representing a collection of database objects, providing an efficient, lazy evaluation approach to database queries.

QuerySets are lazy, meaning they don't hit the database until the data is actually needed, allowing for efficient query optimization.

**Real-life Example:** Filtering and displaying active users in an admin panel.
```python
# This doesn't hit the database yet
active_users = User.objects.filter(is_active=True)

# This hits the database when the data is accessed
for user in active_users:
    print(user.username)
```

---

## select_related vs prefetch_related

`select_related` performs SQL joins for foreign key and one-to-one relationships, fetching related objects in a single database query.

`prefetch_related` performs separate queries for many-to-many and reverse foreign key relationships, then combines the results in Python.

**Real-life Example:** Retrieving blog posts with their authors:
```python
# Using select_related (for ForeignKey)
posts = Post.objects.select_related('author').all()
# Executes 1 query with JOIN

# Using prefetch_related (for ManyToMany)
posts = Post.objects.prefetch_related('tags').all()
# Executes 2 queries: one for posts, one for tags
```
---