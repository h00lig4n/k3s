# Helpful commands

Use these commands to setup user. This is useful for running migrations and other tasks.
Remember to set permissions to minimum required.

1. Create Database CREATE DATABASE my_project_db;
2. Create User CREATE USER my_db_admin WITH PASSWORD 'your_strong_password';
3. Give User Access ALTER DATABASE my_project_db OWNER TO my_db_admin;
4. Give User Access GRANT ALL ON SCHEMA public TO my_db_admin;
