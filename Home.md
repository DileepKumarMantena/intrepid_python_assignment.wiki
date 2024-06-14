Certainly! Below is a detailed wiki for your project. This wiki provides an overview of your project, instructions for setting it up, and descriptions of each view, including their purpose, expected input, and output.

---

# Project Wiki

## Table of Contents
1. [Project Overview](#project-overview)
2. [Setup Instructions](#setup-instructions)
3. [Views and Endpoints](#views-and-endpoints)
    - [Dashboard Items](#dashboard-items)
    - [Bookings](#bookings)
    - [Packages](#packages)
    - [Edit Package](#edit-package)
    - [Delete Package](#delete-package)
    - [Add Package](#add-package)
4. [Running Tests](#running-tests)
5. [Dependencies](#dependencies)

## Project Overview
This project is a web-based application designed to manage travel packages, bookings, and dashboard items. It provides functionality for viewing, adding, editing, and deleting packages. The application also includes features for handling bookings and displaying various dashboard items.

## Setup Instructions
To set up the project locally, follow these steps:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/DileepKumarMantena/intrepid_python_assignment.git
   cd yourproject
   ```

2. **Create a Virtual Environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply Migrations**
   ```bash
   python manage.py makemigrations && python manage.py migrate
   ```

5. **Create a Superuser**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the Development Server**
   ```bash
   python manage.py runserver
   ```

7. **Access the Application**
   Open your web browser and navigate to `http://localhost:8000`.

## Views and Endpoints

### Dashboard Items
**URL:** `http://127.0.0.1:8000/dashboard-items-html/`  
**Method:** `GET`  
**Description:** Fetches and displays all dashboard items.

**Example Usage:**
```python
def dashboard_items(request):
    items = DashboardItem.objects.all()
    return render(request, 'dashboard_items.html', {'items': items})
```

### Bookings
**URL:** `http://127.0.0.1:8000/bookings-html/`  
**Method:** `GET`  
**Description:** Fetches and displays all bookings.

**Example Usage:**
```python
def bookings(request):
    bookings = Booking.objects.all()
    return render(request, 'bookings.html', {'bookings': bookings})
```

### Packages
**URL:** `http://127.0.0.1:8000/`  
**Method:** `GET`  
**Description:** Fetches and displays all packages.

**Example Usage:**
```python
def packages(request):
    packages = Package.objects.all()
    return render(request, 'packages.html', {'packages': packages})
```

### Edit Package
**URL:** `http://127.0.0.1:8000/packages/1/edit/`  
**Methods:** `GET`, `POST`  
**Description:** Edits an existing package. On GET, prepopulates the form with package details. On POST, updates the package with the provided data.

**Example Usage:**
```python
def edit_package(request, package_id):
    package = get_object_or_404(Package, pk=package_id)
    
    if request.method == 'POST':
        form = PackageForm(request.POST)
        if form.is_valid():
            package.overview = form.cleaned_data['overview']
            package.cost = form.cleaned_data['cost']
            package.image_gallery = form.cleaned_data['image_gallery'].split(',')
            package.reviews = form.cleaned_data['reviews']
            package.hotels = form.cleaned_data['hotels'].split(',')
            package.save()
            return redirect('packages')
    else:
        initial_data = {
            'overview': package.overview,
            'cost': package.cost,
            'image_gallery': ','.join(package.image_gallery),
            'reviews': package.reviews,
            'hotels': ','.join(package.hotels),
        }
        form = PackageForm(initial=initial_data)
    
    return render(request, 'edit_package.html', {'form': form, 'package': package})
```

### Delete Package
**URL:** `http://127.0.0.1:8000/delete/1/`  
**Methods:** `GET`, `POST`  
**Description:** Deletes an existing package. On GET, displays a confirmation page. On POST, deletes the package.

**Example Usage:**
```python
def delete_package(request, package_id):
    package = get_object_or_404(Package, pk=package_id)
    
    if request.method == 'POST':
        package.delete()
        return redirect('packages')
    
    return render(request, 'delete_package.html', {'package': package})
```

### Add Package
**URL:** `http://127.0.0.1:8000/packages/add/`  
**Methods:** `GET`, `POST`  
**Description:** Adds a new package. On GET, displays a form for creating a new package. On POST, saves the new package.

**Example Usage:**
```python
def add_package(request):
    if request.method == 'POST':
        form = NewPackageForm(request.POST)
        if form.is_valid():
            new_package = Package(
                overview=form.cleaned_data['overview'],
                cost=form.cleaned_data['cost'],
                image_gallery=form.cleaned_data['image_gallery'].split(','),
                reviews=form.cleaned_data['reviews'],
                hotels=form.cleaned_data['hotels'].split(',')
            )
            new_package.save()
            return redirect('packages')
    else:
        form = NewPackageForm()
    
    return render(request, 'add_package.html', {'form': form})
```

## Running Tests
To run the tests for your project, use the following command:

```bash
python manage.py test
```

### Test Cases

1. **DashboardItemsViewTest**
    - Ensures the dashboard items view loads correctly and displays the expected items.

2. **BookingsViewTest**
    - Ensures the bookings view loads correctly and displays the expected bookings.

3. **PackagesViewTest**
    - Ensures the packages view loads correctly and displays the expected packages.

4. **EditPackageViewTest**
    - Tests the edit package functionality for both GET and POST requests.

5. **DeletePackageViewTest**
    - Tests the delete package functionality for both GET and POST requests.

6. **AddPackageViewTest**
    - Tests the add package functionality for both GET and POST requests.

## Dependencies
- **Django**: The web framework used for building the application.
- **Bootstrap**: For responsive and modern UI components.
- **Python**: The programming language used for development.

Ensure all dependencies are listed in your `requirements.txt` file. Use the following command to generate a `requirements.txt` file if you don't have one:

```bash
pip freeze > requirements.txt
```

---
