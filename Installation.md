## Getting Started

|    Name    | Required version(s) |
| :--------: | :-----------------: |
|   Python   |   3.8 or higher     |
|   Django   |   3.2.7 or higher   |

1. Clone this repository to your computer.
    ```
    git clone https://github.com/Jakarin-Jojo/ThaiMoung.git
    ```
2. Change directory to the repository.
    ```
    cd ThaiMoung
    ```
3. Install virtualenv to your computer.
    ```
    pip install virtualenv
    ```
4. Create virtual environment.
     ```
    python -m venv venv
    ```
5. Activate virtualenv by using this command.

    for Mac OS / Linux
    ```
    source venv/bin/activate
    ```
    for Windows
    ```
    venv\Scripts\activate
6. Install all require packages by this command.
    ``` 
    pip install -r requirements.txt
    ```
7. Create .env file inside mysite (same level as settings.py) and change the debug=True.
    ```
    SECRET_KEY=YOUR_SECRET_KEY
    DEBUG=True
    SOCIAL_AUTH_FACEBOOK_KEY=YOUR_SOCIAL_AUTH_FACEBOOK_KEY
    SOCIAL_AUTH_FACEBOOK_SECRET=YOUR_SOCIAL_AUTH_FACEBOOK_SECRET

    SOCIAL_AUTH_GITHUB_KEY=YOUR_SOCIAL_SOCIAL_AUTH_GITHUB_KEY
    SOCIAL_AUTH_GITHUB_SECRET=YOUR_SOCIAL_AUTH_GITHUB_SECRET

    SOCIAL_AUTH_GOOGLE_OAUTH2_KEY=YOUR_SOCIAL_AUTH_GOOGLE_OAUTH2_KEY
    SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET=YOUR_SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET

    EMAIL_HOST_USER=YOUR_EMAIL_HOST_USER
    EMAIL_HOST_PASSWORD=YOUR_EMAIL_HOST_PASSWORD

    CLOUDINARY_URL=YOUR_CLOUDINARY_URL
    ```
8. Run this command to migrate the database.
    ```
    python manage.py migrate
    ```
9. Start running the server by this command.
    ```
    python manage.py runserver
    ```