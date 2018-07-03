1. Any sensitive credentials shall be stored inside `.env` file. This file should never be uploaded anywhere.
  - This includes everything from `SECRET_KEY`, `CLOUDAMQP_APIKEY`, `CLOUDAMQP_URL`, `DATABASE_URL`, 
2. Login system is secured by the PBKDF2 algorithm with a SHA256 hash, a password stretching mechanism recommended by [NIST](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-132.pdf).
3. `DEBUG` variable in the environment should be set to `False` unless developing. I suggest not touching the `DEBUG` variable on Heroku ever.
4. `DATABASE_URL` is composed of different parts including the ID, password, and database url. It is formatted as such `postgres://[ID]:[PASSWORD]@[DATABASE URL]`

As long as the `.env` file is secured, there shouldn't be much problem regarding security.