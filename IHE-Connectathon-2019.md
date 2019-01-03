# Setting up Nightingale for experimentation (for the IHE Connectathon 2019):

## Spinning up Nightingale using Docker

**Requires Docker.**

1. Clone the repository:

```git clone https://github.com/nightingaleproject/nightingale.git```

2. Change into the clone repository:

```cd nightingale```

3. Checkout the connectathon branch:

```git checkout connectathon19```

4. Build the docker images:

```docker-compose build```

5. Start the docker images:

```docker-compose up```

6. Initialize the database (in another terminal window)"

```docker-compose run app rake db:create db:migrate```

7. Initialize Nightingale to use demonstration user accounts/geographic data:

```docker-compose run app rake nightingale:demo:setup```

Done!

The web interface should be accessible (if using new-ish Docker, localhost or 127.0.0.1 sometimes may need to replaced with a LAN level IP) at `http://localhost:80` or `http://127.0.0.1:80`.

The API endpoint should be accessible (if using new-ish Docker, localhost or 127.0.0.1 sometimes may need to replaced with a LAN level IP) at `http://localhost:3000` or `http://127.0.0.1:3000`.


## Downloading FHIR (or IJE) records from Nightingale

todo


## Submitting FHIR death records to Nightingale from the Death Certification SMART on FHIR app

todo