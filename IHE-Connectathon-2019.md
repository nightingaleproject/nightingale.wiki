# Setting up Nightingale for experimentation (for the IHE Connectathon 2019):

## Spinning up Nightingale using Docker

**Requires [Docker](https://www.docker.com/get-started).**

1. Clone the repository:

```git clone https://github.com/nightingaleproject/nightingale.git```

2. Change into the clone repository:

```cd nightingale```

3. Checkout the connectathon branch:

```git checkout connectathon19```

4. Build and run the docker images:

```docker-compose up --build```

6. Initialize the database (in another terminal window):

```docker-compose run app rake db:create db:migrate```

7. Initialize Nightingale to use demonstration user accounts/geographic data (in another terminal window):

```docker-compose run app rake nightingale:demo:setup```

Done!

The web interface should be accessible at `http://localhost:80` or `http://<local IP>:80`.

The FHIR API endpoint should be accessible at `http://localhost:3000/fhir/v1/death_records.json` or `http://<local IP>:3000/fhir/v1/death_records.json`.

A copy of the Death Certification SMART on FHIR app is accessible at `http://localhost:8080` or `http://<local IP>:8080`.

## Submitting FHIR death records to Nightingale from the Death Certification SMART on FHIR app

Connect to the running copy of the Death Certification SMART on FHIR app that Docker has spun up in a browser (prefer Chrome or Firefox, but IE 9+ will also work): `http://localhost:8080` or `http://<local IP>:8080`

(note: source code is available at: [https://github.com/nightingaleproject/fhir-death-refactor](https://github.com/nightingaleproject/fhir-death-refactor)

You will see the welcome page:

![w1](https://user-images.githubusercontent.com/14923551/50924418-8a651c00-141d-11e9-9597-06413e35ec6c.png)

1. Enter a FHIR endpoint to pull a record from. The default of `https://syntheticmass.mitre.org/fhir` is a good choice.

2. Press "Search", and select a patient. If using the default FHIR endpoint, a good choice is "Nils374 Doyle303".

3. Complete the Death Certification process.

![w2](https://user-images.githubusercontent.com/14923551/50924556-e0d25a80-141d-11e9-94f8-a794b5de6c7f.png)

4. On the final step, "Review and Submit", at the bottom of the page is an endpoint text box you can edit. This is by default set to the same endpoint that was set up by the Docker configuration, so you should not have to change it. 

**Note**: You can also download the FHIR Bundle (in JSON format) right from this Review page to your local computer. To do this, use the "Download FHIR Bundle" at the bottom of this page.

![w3](https://user-images.githubusercontent.com/14923551/50924707-59391b80-141e-11e9-8a80-a2260e10ca4c.png)

5. Click the "Submit" button. The record will be imported into Nightingale, and will appear under the "doc1@example.com" physician account for continued editing/attesting/registration. It will also be available under the "admin@example.com" admin's dashboard page for inspection/exporting.

**Note**: You may need to refresh the admin's dashboard page to see the record appear, if you had the page loaded before submitting it to Nightingale.

## Uploading and Importing records into Nightingale

If, for whatever reason, you cannot POST FHIR records to Nightingale's FHIR endpoint (e.g. due to network proxy issues), the admin user has the ability to directly upload records using a file picker to import them.

1. To do this, log in as the "admin@example.com" user, with password "123456".

2. On the top navigation bar, there is a button called "Admin" (see below), click this.

![t1](https://user-images.githubusercontent.com/14923551/50987215-01aab680-14d7-11e9-875a-1a2e64794968.png)

3. Various admin utilities will be listed. Select the "Import FHIR Records" option.

![t2](https://user-images.githubusercontent.com/14923551/50987216-01aab680-14d7-11e9-85db-25e0d1fcea9f.png)

4. Use the upload tool to choose a valid FHIR XML or JSON record from your local system. Press "Upload" when ready to upload.

![t3](https://user-images.githubusercontent.com/14923551/50987217-01aab680-14d7-11e9-8627-99bd89f51a9c.png)

5. If the record was valid, and imported successfully, you will be redirected back to the dashboard page, and the record will now be listed. If there was an error, you will be redirected to a page displaying the error.

![t4](https://user-images.githubusercontent.com/14923551/50987218-01aab680-14d7-11e9-83d8-c815431f54ec.png)

## Downloading FHIR (or IJE) records from Nightingale

By completing the previous section, or by building a new death record in Nightingale from scratch, you can then export the Nightingale death record as FHIR JSON or XML, or even IJE mortality format. To do this, log in as the "admin@example.com" user, with password "123456". The record will be listed on the dashboard page. You can export/download the record using the download button, as below:

![ng1](https://user-images.githubusercontent.com/14923551/50658001-01a23800-0f66-11e9-82eb-7ad147e91172.png)