# Bank marketing model on AWS

**Which clients should a bank call to sell a term deposit?**

An XGBoost model trained on Amazon SageMaker and deployed as a live endpoint. It scores each client before the call.

On 6,782 clients it had never seen, the model flags 20% of them and finds 61% of those who subscribe.

![Share of called clients who subscribe](images/success_rate.png)

## How it works

```mermaid
flowchart LR
    A[Client data in S3] --> B[Preprocessing in a SageMaker notebook]
    B --> C[XGBoost training job]
    C --> D[SageMaker endpoint]
    E[Streamlit dashboard on EC2] <--> D
```

1. Load 45,211 client records from S3.
2. Remove `duration` (call length), because nobody knows it before the call.
3. Split the data 70/15/15 and fit the encoder on the training rows only.
4. Train XGBoost with extra weight on subscribers, who are only 11.7% of clients.
5. Deploy the model as an endpoint, then test the endpoint itself on the unused 15%.

## Results

| Metric (test set, threshold 0.50) | Value |
|---|---|
| ROC AUC | 0.795 |
| Average precision (0.117 if guessing) | 0.439 |
| Precision | 35.2% |
| Recall | 61.3% |
| Accuracy | 82.3% |

**Why accuracy is not the goal:** a model that says "nobody subscribes" scores 88.3% and finds no one. This model scores lower on accuracy and finds 486 of 793 subscribers.

## Limits

- The random split does not show how the model would do on a future campaign.
- Scores are used for ranking. They are not calibrated probabilities, because subscribers were given extra weight.
- The 0.50 threshold was not tuned to the cost of a call.
- The AWS lab environment is temporary, so there is no live demo.

## Run it

You need an AWS account with SageMaker access. **The endpoint is billed while it runs, so delete it when you finish.**

1. Download `bank-full.csv` from the [UCI repository](https://doi.org/10.24432/C5K306) and upload it to your S3 bucket under `data-notebook/`.
2. In the notebook, set `BUCKET` to your bucket name and `role` to your SageMaker role.
3. Run `notebooks/train_deploy_evaluate.ipynb` in SageMaker.

The bucket name in the saved outputs was replaced with `your-bucket-name`.

## Credits

- **Data:** Moro, Rita and Cortez (2014), [Bank Marketing](https://doi.org/10.24432/C5K306), UCI Machine Learning Repository, CC BY 4.0.
- **Starter code:** the course supplied a starter notebook and Streamlit app, which this project builds on. The app is not included here.
- **Team:** group project, IÉSEG School of Management, 2026: Ansh Arora, Khaled Elzaher, Omar Gharbi.

**My part (Ansh Arora):** trained the XGBoost model on Amazon SageMaker, deployed it as a real-time endpoint and evaluated it on 6,782 unseen clients.
