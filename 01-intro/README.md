# Module 1: Introduction

In this module, we introduce the taxi ride duration example and prepare a Linux-based development environment. We also build the baseline notebook that the rest of the course improves.

To follow along on your own computer, use Python with `pandas`, `pyarrow`, `scikit-learn`, and Jupyter. Start with [Reading Parquet Data](04-read-parquet.md), then train and evaluate a [ride duration model](05-train-duration-model.md). The AWS and GitHub Codespaces lessons describe alternative environments.

## License

The original lesson text in the Markdown files in this module is by Alexey Grigorev for DataTalks.Club and is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The original inline code examples in those lessons are licensed under the [MIT License](LICENSE-MIT.txt).

These licenses apply to the materials identified here. Linked resources, videos, images, datasets, and the separate notebook are outside their scope.

## 1.1 [Introduction](01-introduction.md)

MLOps connects design, training, deployment, and operation around a production ML problem.

## 1.2 [GitHub Codespaces](02-codespaces.md)

Set up a cloud development workspace with a repository, terminal, Docker, and Jupyter access.

## 1.3 [VM in AWS](03-aws-vm.md)

Create an optional Ubuntu VM and install the tools used by the course.

## 1.4 [Reading Parquet Data](04-read-parquet.md)

Read the current NYC taxi data format and install the Parquet engine required by pandas.

## 1.5 [Training a Ride Duration Prediction Model](05-train-duration-model.md)

Build and evaluate a first baseline for taxi ride duration.

## 1.6 [Course Overview](06-course-overview.md)

See how the modules turn a notebook into a tracked, deployed, monitored ML service.

## 1.7 [MLOps Maturity Model](07-maturity-model.md)

Choose an appropriate level of automation for a model and its operating context.

## Homework

More information is available in the [Module 1 homework](https://github.com/DataTalksClub/mlops-zoomcamp/blob/main/cohorts/2025/01-intro/homework.md).

## Optional resources

Use these links when you want to explore the setup or the baseline notebook further.

- [Duration prediction notebook](duration-prediction.ipynb)
- [MLOps maturity model](https://docs.microsoft.com/en-us/azure/architecture/example-scenario/mlops/mlops-maturity-model)
- [Docker installation instructions for Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

## Community Notes

Share community notes and resources below.

* [Local MacOS envprep by Adetbekov](https://github.com/adetbekov/mlops-zoomcamp/blob/main/01-intro/macos-local-envprep.md)
* [Environment Setup by Ayoub](https://github.com/ayoub-berdeddouch/mlops-journey/blob/main/intro-01.md)
* [Intro, Environment Setup, and MLOps Maturity Models by Bala](https://github.com/balapriyac/DTC-MLOps-Zoomcamp/tree/main/week1)
* [GCP Environment Setup by Piyush](https://github.com/piyush-an/MLOps-ZoomCamp/blob/main/01-Introduction/infrastructure.md)
* [Microsoft Azure Environment Setup by Olaide](https://github.com/josepholaide/MLOps-Practice/blob/main/Week%201/README.md)
* [Environment Preparation using GCP and pyenv by Dani](https://github.com/syahrulhamdani/dtc-mlops/blob/main/week-1-introduction/README.md)
* [Useful links by Zioalex](https://github.com/zioalex/mlops-zoomcamp/blob/main/My_notes_week1.md)
* [Notes by Alvaro Navas](https://github.com/ziritrion/mlopszoomcamp/blob/main/notes/1_intro.md)
  * [Environment setup on GCP](https://gist.github.com/ziritrion/3214aa570e15ae09bf72c4587cb9d686)
  * [Docker cheatsheet](https://gist.github.com/ziritrion/1842ca8a4c4851602a8733bba19ab6050)
  * [Conda cheatsheet](https://gist.github.com/ziritrion/8024025672ea92b8bdeb320d6015aa0d)
  * [Git cheatsheet](https://gist.github.com/ziritrion/d73ca65bf4d19c79ca842a55853cb962)
  * [Python and data libraries cheatsheet](https://gist.github.com/ziritrion/9b80e47956adc0f20ecce209d494cd0a)
* [Cloud server setup using Deploifai by 98sean98](https://github.com/98sean98/mlops-zoomcamp/blob/main/01-intro/deploifai-server/readme.md)
* [Notes from first lesson by Neimv](https://gitlab.com/neimv/mlops/-/blob/main/lessons_weeks/notes_1.md)
* [Course preliminaries by particle1331](https://particle1331.github.io/ok-transformer/nb/mlops/01-intro.html)
* [Notes by Francisco Delca](https://github.com/FDelca/mlops_datatalks_notes/blob/main/Week1/Week1-LearningNotes.ipynb)
* [MLOps primer by Lorenz](https://github.com/LoHertel/Road-to-MLOps/blob/main/01-primer/README.md)
* [Notes for Week 1 by Bhagabat](https://github.com/BPrasad123/MLOps_Zoomcamp/tree/main/Week1)
* [MLOps introduction by Pathik Ghugare](https://github.com/pathikg/MLOps-Zoomcamp-DataTalks/blob/main/week-01-introduction/MLOps-Introduction.md)
* [Module 1 Notes by Stephen Barrie](https://stephen137.github.io/posts/MLOps_Zoomcamp_Week1/MLOps_Zoomcamp_Week_1.html)
* [Module 1 Notes by Hongfan](https://github.com/Muhongfan/MLops/blob/main/01-intro/README.md)
* [Comprehensive MLOps guide by Nithish Prabhu](https://ntp3105.github.io/Comprehensive-MLOps/Week-1/Introduction%20to%20MLOps.html)
* [Environment setup troubleshooting by thatwonguy](https://github.com/thatwonguy/mlops-zoomcamp/blob/personal/01-intro/README.md)
* [Chapter 1 notes by Marcus](https://github.com/mleiwe/mlops-zoomcamp/blob/Ch1_Marcus/cohorts/2024/01-intro/Ch1_Notes.md)
* [GCP setup instructions by Marcus](https://github.com/mleiwe/mlops-zoomcamp/blob/Ch1_Marcus/cohorts/2024/01-intro/GoogleCloudSetUpNotes.md)
* [Machine Learning Essentials by Niting](https://github.com/niting9881/course-mlops-zoomcamp/blob/main/01-intro/README.md)
* [GCP Environment Setup with Terraform by Artem](https://github.com/Ladn0/mlops-zoomcamp/tree/main/01-intro/notes)
* [Week 1 local setup hints by hannarud](https://github.com/hannarud/mlops-zoomcamp-2025/blob/main/week1_notes.md)
* [Week 1 detailed notes by Muhammad Shifa](https://github.com/MuhammadShifa/mlops-zoomcamp2025/tree/main/01-introduction#readme)
* Send a PR, add your notes above this line
