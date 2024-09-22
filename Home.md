Here is a complete GitHub Wiki page in markdown format for the `django-nice` library, listing all classes, functions, and methods for each module based on the provided files.

---

# `django-nice` Library Documentation

## Table of Contents
- [config.py](#configpy)
- [frontend.py](#frontendpy)
- [signals.py](#signalspy)
- [sse.py](#ssepy)
- [urls.py](#urlspy)
- [views.py](#viewspy)

---

## `config.py`

### Classes

- **`Config`**  
  Singleton class for managing configuration and setting up Django environment dynamically.

#### Methods
- `__new__(cls)`  
  Creates a singleton instance and sets up the Django environment.

- `setup_django_environment(cls)`  
  Configures Django environment variables dynamically.

- `_find_django_settings(cls)`  
  Attempts to find the Django settings module dynamically.

- `configure(cls, host, api_endpoint='/api')`  
  Configures the host and API endpoint for the instance.

- `get_host(cls)`  
  Returns the host of the current configuration.

- `get_api_endpoint(cls)`  
  Returns the API endpoint of the current configuration.

- `add_urls_to_project(cls, urlpatterns, app_label, model_name, field_name, object_id)`  
  Registers model-related URLs dynamically and connects signals.

---

## `frontend.py`

### Functions

- **`bind_element_to_model`**  
  Binds a frontend element (such as a text field or checkbox) to a Django model, automatically syncing field data with the backend.

#### Parameters:
- `element`: The frontend UI element to bind.
- `app_label`: The Django app label.
- `model_name`: The Django model name.
- `object_id`: The object's primary key.
- `fields`: List of fields to bind.
- `element_id`: ID of the HTML element.
- `property_name`: Property to bind (default: `value`).
- `dynamic_query`: Query to fetch the object dynamically.

#### Internal Functions:
- `fetch_initial_data()`: Fetches the initial data for the fields.
- `update_data(field_name, value)`: Updates a specific field in the model with new data.
- `on_frontend_change(e)`: Handles changes in the frontend and updates the model.
- `set_value_in_element(new_data)`: Updates the element when a server-side event occurs.

---

## `signals.py`

### Functions

- **`model_update_signal(sender, instance, **kwargs)`**  
  Signal handler for updating model data and notifying listeners via SSE.

- **`setup_signals(app_label, model, signal_handler)`**  
  Sets up a signal handler for the given model.

- **`register_signals_dynamically(app_label, model_name)`**  
  Dynamically registers signals for a model based on app and model names.

---

## `sse.py`

### Classes

- **`SSEManager`**  
  Manages Server-Sent Events (SSE) for models and their fields.

#### Methods
- `register_listener(cls, model_name, object_id, field_name)`  
  Registers a listener for a specific model field to receive SSE updates.

- `notify_listeners(cls, model_name, object_id, field_name, new_value)`  
  Notifies all listeners of changes to a field.

- `stream_updates(cls, request, app_label, model_name, object_id, field_name)`  
  Streams updates to the frontend for a specific field using SSE.

---

## `urls.py`

### Functions

- **`register_endpoints(app_label, model_name, field_name, object_id, api_endpoint)`**  
  Registers endpoints for model data and SSE for a given app, model, field, and object ID.

---

## `views.py`

### Classes

- **`ModelAPI`**  
  Handles API requests for retrieving and updating model fields.

#### Methods

- `get(self, request, app_label, model_name, object_id, field_name)`  
  Handles GET requests to retrieve the value of a specific field.

- `post(self, request, app_label, model_name, object_id, field_name)`  
  Handles POST requests to update the value of a specific field.

---

This documentation covers the basic structure and functionality of the `django-nice` library, detailing the classes, methods, and functions across its core modules. Each module's functionality is aimed at syncing frontend elements with Django models, handling signals, and managing server-sent events (SSE).