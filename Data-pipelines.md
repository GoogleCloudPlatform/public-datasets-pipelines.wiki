We use a cloud-native, data pipeline architecture for onboarding public datasets to Google Cloud.

For a conceptual overview, please see our [blog post](https://cloud.google.com/blog/topics/developers-practitioners/datasets-google-cloud-introducing-our-new-reference-architecture).

The architecture unifies the representation of infrastructure components (GCP resources and IAM policies) and data pipelines (Airflow DAGs and variables) through the use of YAML files. From YAML configuration, we can bootstrap DAGs and Google Cloud resources, as well as deploy the pipelines to an existing [Cloud Composer](https://cloud.google.com/composer) environment.

# Architecture overview

![public-datasets-pipelines](https://github.com/GoogleCloudPlatform/public-datasets-pipelines/blob/main/images/architecture.png)