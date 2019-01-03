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

6. Initialize the database (in another terminal window):

```docker-compose run app rake db:create db:migrate```

7. Initialize Nightingale to use demonstration user accounts/geographic data:

```docker-compose run app rake nightingale:demo:setup```

Done!

The web interface should be accessible (if using new-ish Docker; localhost or 127.0.0.1 sometimes may need to replaced with a LAN level IP) at `http://localhost:80` or `http://127.0.0.1:80`.

The API endpoint should be accessible (if using new-ish Docker; localhost or 127.0.0.1 sometimes may need to replaced with a LAN level IP) at `http://localhost:3000` or `http://127.0.0.1:3000`.

The FHIR endpoint is: `http://localhost:3000/fhir/v1/death_records.json`.


## Submitting FHIR death records to Nightingale from the Death Certification SMART on FHIR app

Launch the Death Certification SMART on FHIR app: [Launch](https://launch.smarthealthit.org/ehr.html?app=https%3A%2F%2Fnightingaleproject.github.io%2Ffhir-death-refactor%2Flaunch%3Flaunch%3DeyJhIjoiMSIsImYiOiIxIn0%26iss%3Dhttps%253A%252F%252Flaunch.smarthealthit.org%252Fv%252Fr3%252Ffhir&user=)

(note: source code is available at: [https://github.com/nightingaleproject/fhir-death-refactor](https://github.com/nightingaleproject/fhir-death-refactor)

1. Log in as the default selected physician (Susan A Clark, MD).

2. Select a patient. "Mrs. Mabelle MacGyver" is recommended, as this patient is deceased and has various medical history elements available.

3. Complete the Death Certification process.

4. On the final step, "Review and Submit", at the bottom of the page is an endpoint text box you can edit. Set this value to match your locally running Nightingale instance, such as: `http://127.0.0.1:3000/fhir/v1/death_records.json`.

5. Click the "Submit" button. The record will be imported into Nightingale, and will appear under the "doc1@example.com" physician account for continued editing/attesting/registration. It will also be available under the "admin@example.com" admin's dashboard page for inspection/exporting.

Note: You may need to refresh the admin's dashboard page to see the record appear, if you had the page loaded before submitting it to Nightingale.

## Downloading FHIR (or IJE) records from Nightingale

By completing the previous section, or by building a new death record in Nightingale from scratch, you can then export the Nightingale death record as FHIR JSON or XML, or even IJE mortality format. To do this, log in as the "admin@example.com" user, with password "123456". The record will be listed on the dashboard page. You can export/download the record using the download button, as below:

![ng1](https://user-images.githubusercontent.com/14923551/50658001-01a23800-0f66-11e9-82eb-7ad147e91172.png)