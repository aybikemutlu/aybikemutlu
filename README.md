<p align="center">
  <img width="100%" src="./assets/tokyo.png?v=65de0cc" alt="Hi, I'm Aybike! A pixel art view of Tokyo Tower at dusk from my desk." />
</p>

<p align="center">
  <strong>Aybike Mutlu · Computer Science with Artificial Intelligence</strong><br />
  University of Sussex<br />
  <img src="./assets/year-abroad.svg" width="690" alt="Currently spending my year abroad at Waseda University in Tokyo, Japan." />
</p>

<p align="center"><img src="./assets/sakura.svg" width="360" alt="" /></p>

## 🐜 [Evolutionary Robot Adaptation](https://github.com/aybikemutlu/evolutionary-robot-adaptation)

**University of Sussex · Evolutionary robotics · Coursework grade 93/100**

Could a robot learn to walk again after losing part of a leg? I built a neural controller in Python and NumPy, shortened one leg of a simulated Ant in MuJoCo and ran 18 paired experiments. I expected more genetic diversity to help, but the more diverse populations gained less fitness on average.

[Watch the Ant before and after damage](https://github.com/aybikemutlu/evolutionary-robot-adaptation/blob/main/assets/ant-comparison.gif) · [Read my research report](https://github.com/aybikemutlu/evolutionary-robot-adaptation/blob/main/report.pdf)

## 💻 [Distributed Job Runner](https://github.com/aybikemutlu/distributed-job-runner)

**My first full-stack project · Software Engineering Internship at S4E**

I built a React interface where you can submit a job, leave the page and come back to check the result. FastAPI returns a run ID, RabbitMQ queues the job and a Celery worker saves the result in PostgreSQL.

<details>
<summary><strong>What did I learn from an empty table?</strong></summary>

My first backend task was to save how many URLs a crawler found. Later, I built a table to show which URLs it found. That's when I realised I'd saved the count but had no rows to display. If I started again, I'd sketch the screen and write out the response I'd want from the API before deciding what to store.

[See the architecture](https://github.com/aybikemutlu/distributed-job-runner#how-it-works)

</details>

## 🧠 Applied Machine Learning

**University of Sussex · 85/100 overall for both tasks**

In both projects, I wanted to know where my best model still made mistakes.

### 👁️ [Facial Landmark Detection](https://github.com/aybikemutlu/facial-landmark-detection)

I trained a **PyTorch CNN** and a **Ridge regression** model to locate five points on a face. Ridge had the lowest mean error (7.26 pixels), but the CNN did slightly better at the 90th percentile. [Seeing the predictions on tilted faces](https://github.com/aybikemutlu/facial-landmark-detection#where-did-the-model-get-it-right) helped me understand where Ridge struggled.

### 💬 [Sentiment Analysis with Noisy Labels](https://github.com/aybikemutlu/sentiment-analysis-with-noisy-labels)

My first clue that something was off was how many movie reviews started with `Subject:`. I filtered out email-like texts and compared three **scikit-learn** classifiers. Bernoulli Naive Bayes led on validation, but on longer reviews from NLTK it missed 615 of 1,000 positive reviews. TF-IDF and logistic regression reached **80.6% accuracy** on that dataset. [Compare the confusion matrices](https://github.com/aybikemutlu/sentiment-analysis-with-noisy-labels#what-happened-when-i-switched-datasets)

## 🛰️ SpaceMedical

**🏆 Code for Hodogaya Award · NASA Space Apps Challenge Tokyo 2026**

My teammate and I built a prototype to help astronauts follow changes in their health over time. I worked on the **Python and FastAPI backend**. We also used MediaPipe for camera-based exercise tracking and React with TypeScript for the interface.

<details>
<summary><strong>What did we want astronauts to see?</strong></summary>

Imagine looking at your sleep, exercise and body composition records after several weeks in space. We wanted to make it easy to look back and see how those measurements changed together. That question shaped how we presented trends in the prototype.

</details>

## 🌸 What I'm working on in Tokyo

When I moved to Japan, I found myself taking screenshots just to translate a few lines of Japanese.

So I've been working on a **macOS translation overlay** with a teammate. The idea is to read the translation right where the original text appears, without switching apps.

<details>
<summary><strong>What happens when I scroll?</strong></summary>

Getting the text on screen was only part of the problem. When I scrolled, the translation could stay behind or flicker as the same line was detected again. We've been experimenting with how to keep the text in place and make the font size more consistent.

</details>

## 🎨 Tools I've used

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-D5CCFF?style=for-the-badge&amp;logo=python&amp;logoColor=33284F" />
  <img alt="Java" src="https://img.shields.io/badge/Java-E5CBFE?style=for-the-badge&amp;logo=openjdk&amp;logoColor=33284F" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-F2CAEB?style=for-the-badge&amp;logo=typescript&amp;logoColor=33284F" />
  <img alt="React" src="https://img.shields.io/badge/React-FFD1DF?style=for-the-badge&amp;logo=react&amp;logoColor=33284F" /><br />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-BDE3EF?style=for-the-badge&amp;logo=fastapi&amp;logoColor=33284F" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-CDDBFF?style=for-the-badge&amp;logo=postgresql&amp;logoColor=33284F" />
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-D5CCFF?style=for-the-badge&amp;logo=rabbitmq&amp;logoColor=33284F" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-E5CBFE?style=for-the-badge&amp;logo=docker&amp;logoColor=33284F" /><br />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-FFD1DF?style=for-the-badge&amp;logo=pytorch&amp;logoColor=33284F" />
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F2CAEB?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=33284F" />
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-CDDBFF?style=for-the-badge&amp;logo=numpy&amp;logoColor=33284F" />
  <img alt="pandas" src="https://img.shields.io/badge/pandas-BDE3EF?style=for-the-badge&amp;logo=pandas&amp;logoColor=33284F" />
</p>

## 💜 Beyond coding

At Sussex, I've been an International Student Ambassador and Vice President of the Women in Business & Finance Society. I was also a runner-up in the Adobe × EDI Challenge in 2025.

If you'd like to talk about projects, studying abroad or life in Tokyo, let's [connect on LinkedIn](https://www.linkedin.com/in/aybike-mutlu-387213245/).

<p align="center"><img src="./assets/sakura.svg" width="360" alt="" /></p>
