# Risk-Aware Critics for LLM Actor-Critic Agents on ALFWorld

CSCE 642 final project. A prompt-only, LAC-inspired agent on ALFWorld that compares four methods using GPT-5 mini through the TAMU API: Baseline, CVaR, Adaptive, and Full (CVaR + adaptive critic weight). Nothing is trained.

Video: [YouTube URL]
Code: https://github.com/QuangChrono/CSCE642-Final

Our code builds on the original LAC implementation (https://github.com/drdh/LAC) and the ALFWorld environment (https://github.com/alfworld/alfworld).

## 1. Open the notebook in Colab

1. Open `lac_CVAR_compare.ipynb` from the repository in Google Colab.
2. A CPU runtime is enough, because all model calls go through the API.

## 2. Create the API key secret

The notebook reads the TAMU API key from Colab Secrets, so the key is never written into the notebook or the repository.

1. In Colab, click the key icon (Secrets) in the left sidebar.
2. Click "Add new secret".
3. Name: `TAMU_API_KEY`. Value: your TAMU API key.
4. Name: `TAMU_CF_AUTH`. Value: your CF_Authorization cookies.

A guide to setting up the TAMU API is available at https://docs.tamus.ai/docs/prod/api-tool/api-docs/

## 3. Run the experiments

Run the notebook cells in order. The settings used in the report are:

| Setting | Value |
| --- | --- |
| Model | GPT-5 mini (`protected.gpt-5-mini`) via the TAMU API |
| Games | 18 unseen games, 3 per task type |
| Methods | Baseline, CVaR, Adaptive, Full |
| Episodes | 72 (each method plays each game once) |
| Max steps per episode | 30 |
| Candidate actions per step | up to 5 |
| History window | 10 action-observation pairs |
| Temperature | 1 |
| Critics in variants (M) | 3 |
| Outcome bins | 5 (values 0, 0.25, 0.5, 0.75, 1) |
| CVaR level (tau) | 0.3 |
| Base critic weight (beta0) | 5 |
| Disagreement coefficient (lambda) | 10 |
| Random seed | 0 |

The adaptive critic weight is beta = beta0 / (1 + lambda * sigma), where sigma is the disagreement between the critics.

## 5. Expected cost and output

Running all 72 episodes makes roughly 40 to 70 model calls per episode, and each episode takes about 4 to 6 minutes. Variants use about 2.8 times the tokens of the baseline. Running time depends on API latency, so Colab may disconnect on a slow connection. Keep the tab open, or save intermediate results to Google Drive.

The notebook reports success rate by task type and the average steps, model calls, tokens, and seconds per episode.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `SecretNotFoundError` | The secret name must match exactly: `TAMU_API_KEY` and `TAMU_CF_AUTH` |
| 401 or 403 from the API | The key is expired or invalid. Create a new one and update the secret. |
