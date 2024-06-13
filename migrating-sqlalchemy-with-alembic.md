# Migrate SQLAlchemy Models with Alembic

To migrate changes in your SQLAlchemy model, you would typically use a migration tool like Alembic. Here are the general steps:

1. Install Alembic if you haven't done so already. You can do this via pip:

```bash
pip install alembic
```

2. Initialize Alembic in your root directory. This will create an `alembic` directory with the necessary files:

```bash
alembic init alembic
```

3. Configure Alembic to know your database and models. This is done by editing `alembic.ini` or `env.py`, we are going to use `env.py` to get the database URL from the environment variables:


```python
# env.py
...
import os
import dotenv
...

dotenv.load_dotenv()
DB_USER = os.getenv("DB_USER")
DB_PASSWORD = os.getenv("DB_PASSWORD")
DB_HOST = os.getenv("DB_HOST")
DB_NAME = os.getenv("DB_NAME")

SQLALCHEMY_DATABASE_URL = f"postgresql://{DB_USER}:{DB_PASSWORD}@{DB_HOST}/{DB_NAME}"

config = context.config
config.set_main_option('sqlalchemy.url', SQLALCHEMY_DATABASE_URL)
```

4. Add the target metadata to the `env.py` file:

```python
# env.py
...
from app.common.database import Base # import your base from whete you declared it 

target_metadata = Base.metadata
...
```

4. Generate a migration script:

```bash
alembic revision --autogenerate -m "Your message about this migration"
```

5. Run the migration:
Please note that you need to replace "Your message about this migration" with a brief description of the changes you made to your model.

```bash
alembic upgrade head
```

Repeat steps 4 and 5 every time you make changes to your models.


NOTE: always check the generated migration script before running it to ensure it's doing what you expect. Sometimes, the autogenerate feature may not generate the correct migration script, and you may need to tweak it manually.
