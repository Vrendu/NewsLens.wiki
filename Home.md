

Database Schema

. Users Table
This table will store user information, including login credentials, roles, and timestamps for tracking purposes.

sql
Copy code
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
2. Sessions Table (Optional)
If you want to track user sessions or store refresh tokens, this table will be helpful for session management.

sql
Copy code
CREATE TABLE sessions (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    refresh_token VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP
);
3. Articles Table
This table stores metadata for news articles fetched by your app.

sql
Copy code
CREATE TABLE articles (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    url TEXT UNIQUE NOT NULL,
    source VARCHAR(100),
    published_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
4. User_Saved_Articles Table
This table will be used to store the association between users and the articles they’ve saved or bookmarked.

sql
Copy code
CREATE TABLE user_saved_articles (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    article_id INTEGER REFERENCES articles(id) ON DELETE CASCADE,
    saved_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    notes TEXT -- Optional notes a user can add to saved articles
);
5. Categories Table (Optional for Categorization of Articles)
If you want to categorize articles by type (politics, sports, etc.), you can use this table.

sql
Copy code
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE article_categories (
    article_id INTEGER REFERENCES articles(id) ON DELETE CASCADE,
    category_id INTEGER REFERENCES categories(id) ON DELETE CASCADE,
    PRIMARY KEY (article_id, category_id)
);
6. User_Roles Table (Optional for Role Management)
If you decide to implement role-based access control, a table for user roles can help.

sql
Copy code
CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE user_roles (
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    role_id INTEGER REFERENCES roles(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, role_id)
);
Summary:
users: Stores user credentials and profile details.
sessions: Tracks user sessions or tokens (optional).
articles: Stores articles’ metadata (title, content, source).
user_saved_articles: Tracks user-bookmarked articles.
categories/article_categories: (Optional) Organizes articles into categories.
roles/user_roles: (Optional) Manages role-based access control.