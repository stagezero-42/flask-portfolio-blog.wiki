
    flask-portfolio-blog/
    ├── app/                                  # Main application package
    │   ├── __init__.py                       # Initializes the Flask application, registers blueprints, and extensions.
    │   ├── admin/                            # Admin blueprint for managing site content.
    │   │   ├── __init__.py                   # Initializes the 'admin' Flask Blueprint.
    │   │   ├── forms.py                      # Defines WTForms for admin functionalities like login, post creation, footer icon management, and copyright updates.
    │   │   ├── routes.py                     # Defines routes for admin functionalities such as login, dashboard, post management (add, edit, delete, set category), Trix editor attachment uploads, and footer/copyright management.
    │   │   └── templates/                    # Contains HTML templates specifically for the admin section.
    │   │       └── admin/
    │   │           ├── add_post.html         # HTML template for the 'Add New Post' page, including a Trix editor.
    │   │           ├── dashboard.html        # HTML template for the Admin Dashboard, displaying posts with options to manage categories and delete posts.
    │   │           ├── edit_footer_icon.html # HTML template for editing an existing footer icon, allowing changes to name, URL, icon image, and order.
    │   │           ├── edit_post.html        # HTML template for editing an existing blog post, including a Trix editor.
    │   │           ├── login.html            # HTML template for the admin login page.
    │   │           └── manage_footer.html    # HTML template for managing footer icons (add, reorder, delete) and updating the copyright message.
    │   ├── config.py                         # Defines configuration classes (Development, Testing, Production, Default) for the Flask application, loading sensitive data from a .env file.
    │   ├── extensions.py                     # Initializes Flask extensions like SQLAlchemy (database), Migrate (database migrations), CSRFProtect (security), and LoginManager (user sessions).
    │   ├── main/                             # Main blueprint for the user-facing parts of the website.
    │   │   ├── __init__.py                   # Initializes the 'main' Flask Blueprint for core application routes.
    │   │   ├── routes.py                     # Defines routes for the main application, including the homepage, portfolio, blog, and individual post views.
    │   │   └── templates/                    # Contains HTML templates for the main, user-facing parts of the website.
    │   │       ├── base.html                 # Base HTML template providing the main structure (header, navigation, footer) for all user-facing pages.
    │   │       ├── errors/                   # Contains HTML templates for custom error pages.
    │   │       │   ├── 404.html              # Custom HTML template for '404 Page Not Found' errors.
    │   │       │   └── 500.html              # Custom HTML template for '500 Internal Server Error' errors.
    │   │       └── main/
    │   │           ├── blog.html             # HTML template for displaying a paginated list of blog posts.
    │   │           ├── index.html            # HTML template for the website's homepage, displaying a featured post.
    │   │           ├── portfolio.html        # HTML template for displaying a paginated list of portfolio items.
    │   │           └── view_post.html        # HTML template for displaying a single, full blog post or portfolio item.
    │   ├── models.py                         # Defines the database schema using SQLAlchemy models, including User, Post, FooterIcon, and SiteConfiguration.
    │   └── static/                           # Contains static assets like CSS, JavaScript, and images.
    │       ├── css/
    │       │   └── style.css                 # Main CSS stylesheet for the application, including global styles and Trix editor overrides.
    │       └── js/
    │           └── main.js                   # Main JavaScript file for client-side interactions (currently minimal).
    ├── migrations/                           # Directory for Alembic database migration scripts.
    │   ├── alembic.ini                       # Configuration file for Alembic, specifying settings for database migrations.
    │   └── env.py                            # Alembic environment script that sets up the context for running migrations, connecting to the database defined in the Flask app.
    ├── README.md                             # Provides an overview of the Flask Portfolio & Blog project, including setup and deployment instructions. [cite: 1]
    ├── requirements.txt                      # Lists the Python package dependencies required to run the project.
    └── run.py                                # Script to create and run the Flask application, also providing a shell context and a basic DB initialization 
