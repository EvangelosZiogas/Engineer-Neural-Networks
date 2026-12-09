AI Engineer Career Path Portfolio
Portfolio projects covering neural network engineering, LLM operations, AI applications, and AI agent development.

Classifying Banking Intent from Customer Queries
End-to-end NLP classification system for customer banking intent across 77 intent classes, comparing a traditional MLP classifier against a LoRA-finetuned RoBERTa transformer.

Pipeline:

1. Exploratory Data Analysis: Query text visualization, class distribution analysis.
2. MLP Baseline: Text preprocessing pipeline, training, and classification report.
3. LoRA Finetuning: Parameter-efficient finetuning of RoBERTa on the same task.
4. Comparison: A delta table (RoBERTA-LoRA − MLP) highlighting where the transformer improves on the baseline.

Additional considerations:

- PII protection pipeline for sensitive financial data

Notes: Trained on local hardware with limited epochs. The validation loss indicates further training would improve results. A saved checkpoint was used for the evaluation. The training notebook is provided for retraining.



![Δ F1 per intent](diff_table.png)

*RoBERTa − MLP. Positive = RoBERTa better.*  

Interpretation: The table "diff" shows us the changes from the RoBERTa model in comparison with the MLP one. Positive means RoBERTa is better, negative means the MLP is better. Due to the limited nature of my CPU for this exercise,  I used a small amount of epochs for training. A higher amount would have likely have yielded better results since the validation loss was still improving. Likewise small values were used for the LORA finetuner, possibly a further point as to how there was barely any change, and in some cases the f1-score even worsened a bit.  

