# Multimodal Fungi Classification Case Study

## Goal
Classify wild fungi into 22 species from a photograph and its observation
metadata. Build and compare three models, serve them in a web app and present your
work.

## Data
- `data/fungi_data.csv` holds the observation metadata, with the target column `species`
- `data/images/` holds the photographs, linked to the table via `filename`

These are the reference paths, relative to your project folder. Your code has to
read the original data from exactly these paths, because we place the data there
to run your training.

Split the data yourself. How you split, clean and prepare it is part of the task.

The data is a subset of FungiTastic (Picek et al., *FungiTastic: A Multi-Modal
Dataset and Benchmark for Image Categorization*, CVPR Workshops 2025), licensed
under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Use
it only for this course, cite it in your slides and README, and do not share it.

This is an educational project. Neither the data nor your models are suitable for
deciding whether a mushroom is safe to eat.

## Tasks
1. **Business case.** Before you build anything, decide on a business case for
   this system and think how this will influence development. The
   choice drives the rest of the project, including which metrics you report, how
   you treat uncertain predictions and what the app shows.
2. **Tabular model** trained on metadata only.
3. **Image model** trained on images only.
4. **Fusion model** combining both.
5. **Benchmark** all three on the same split. Choose the metrics that fit your
   business case and justify them.
6. **Extensions.** Make your system tell the user how far to trust it. Add an
   uncertainty measure to every model's prediction. Build a drift detection that
   flags when new data differs from the data you trained on. Apply one XAI method
   and explain what it shows. How you do each of these, and where it sits in your
   system, is up to you.
7. **Web app** with a FastAPI backend and a Streamlit frontend (see below).

Model choice is up to you, pretrained models are allowed. The demo must run on a laptop.

## Web App
Build a pipeline that takes the data exactly as provided and turns it into model
input. We will upload raw test data in the format described below and expect the
app to return predictions without any manual step in between. Your pipeline has to
do all the cleaning and preparation itself, such as fixing formats, handling
missing or unexpected values and matching every row to its image. It must return a
prediction for every `observationID` and must not crash on input it has not seen
before.

The app must provide an **API** to upload images and metadata programmatically:
- **Single prediction.** `POST /predict` with one metadata row as JSON and one
  image file. Returns JSON with each model's prediction and your extensions.
- **Batch prediction.** `POST /predict/batch` with a list of metadata rows as JSON
  and the matching image files. Returns JSON with the predictions and your
  extensions per `observationID`.

The app must also provide a **user interface** to upload an image and enter its
metadata manually. For every upload, it shows:
- **Results.** The predictions of the tabular, image and fusion model.
- **Extensions.** The uncertainty of each model's prediction, the drift result for
  the uploaded data and the XAI explanation.

Write species names exactly as in the `species` column of `fungi_data.csv`.

## Test Data Format
We test your app with new observations you have not seen. They come as a CSV with
the same columns as `fungi_data.csv`, except `species`, together with the images
named in `filename`. This data is raw and uncleaned, just like your training data.

Only use information that would really be available when a new observation is
classified.

## Presentation
Explain what you did and why, not how the code works:
- **Business case.** Who uses the system, for which decision, and how this shaped
  your choice of metrics.
- **Data.** What you found in the data, how your pipeline cleans and prepares raw
  input, what you removed or kept, how you split it, and which data decision made
  the biggest difference.
- **Models.** Why you chose each model, how the fusion model combines photo and
  metadata, and how the three models compare on your metrics.
- **Extensions.** For uncertainty, drift detection and XAI, what you chose, what
  it is supposed to tell the user and why it fits your business case.

Give a reason for every decision. An attempt that failed can still count if you
can explain why. Do not show code on your slides.

## Deliverables
Upload your project as one archive (zip, tar or similar) to the e-learning course
by **06.01.2027, 23:59**. How you package it and make it
runnable is up to you. It contains:
- **Code** for the pipeline, the model training and the app.
- **Training.** Runnable training for all three models from the data in `data/`.
  It should take roughly 1 hour on a laptop. Build on pretrained models instead of
  training large models from scratch.
- **Model weights** of your trained models, so the app starts without retraining.
- **Environment.** Your project must run with Python 3.14.x. In the same folder as your README, include a file named
  `requirements.txt`. List every external Python package you use for training
  or for running the app, one package name per line. Version numbers are optional.

  For example, a `requirements.txt` file could look like this:

  ```text
  fastapi
  streamlit
  pandas
  scikit-learn
  ```

  Use the packages your own project needs.
- **README** with the exact commands to set up the environment, run the training
  and start FastAPI and Streamlit.
- **Slides** as PDF.

Your code should read from `data/images` and `data/fungi_data.csv`. Please do not reupload the original data.

*The e-learning upload is limited to 200 MB.*

**Upload the final submission in the e-learning. We will only consider submissions uploaded in the e-learning.**

*Advice: Before you submit, unpack your archive into an empty folder, create a fresh
environment and follow only your README. If the app does not start this way, it will likely break for us as well.*

## Grading
Submission deadline is the 06. January 2027, 11:59 PM (in the e-learning course).

Submission is conducted in groups. If you did not register for the bonus project or enrol in a group, submission is not possible.

We grade your submission and your presentation together. You have to pass both.
If either one fails, the whole project fails. Grades are assigned individually not for the whole group.

The project result is either fail or a grade improvement of 0.3 or 0.7. The
improvement is only applied to your exam grade if you pass the exam.

The grade is based on two things:
- **Runnable solution.** Your app starts with your README and handles our test data.
- **Reasoning.** How well you justify your choices in the presentation, from the
  business case to the data, the models and the extensions.

## Minimum requirements for grading

We will only grade submissions that meet all three requirements below.

1. **Data paths.** When we place the course data in your project folder, your
   training code must read the metadata from `data/fungi_data.csv` and the images
   from `data/images/`, without anyone having to move or rename files. Leave the
   original course data out of your archive.
2. **API endpoints.** The running FastAPI app must provide both endpoints with
   exactly these paths and the `POST` method: `POST /predict` for a single
   observation and `POST /predict/batch` for a batch of observations.
3. **Dependency file.** The submitted archive must contain a file named exactly
   `requirements.txt` in the same folder as your README.

## Minimum requirements for grading

We will only grade submissions that meet all three requirements below.

1. **Data paths.** When we place the course data in your project folder, your
   training code must read the metadata from `data/fungi_data.csv` and the images
   from `data/images/`, without anyone having to move or rename files. Leave the
   original course data out of your archive.
2. **API endpoints.** The running FastAPI app must provide both endpoints with
   exactly these paths and the `POST` method: `POST /predict` for a single
   observation and `POST /predict/batch` for a batch of observations.
3. **Dependency file.** The submitted archive must contain a file named exactly
   `requirements.txt` in the same folder as your README.