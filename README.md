# Stable Diffusion: Personalization and Forensics

Teaches Stable Diffusion 1.5 a new subject, then asks the opposite question: can you tell which images a model was trained on?

## Personalization

- **DreamBooth with LoRA:** fine-tunes the model on a few photos so that a token (`TOK`) refers to a specific subject.
- **SDEdit:** edits an existing image by adding noise and denoising it with a text prompt.

| Method | Keeps the subject's identity | Keeps the original layout |
|---|---|---|
| SDEdit only | No | Yes |
| DreamBooth only | Yes | No |
| DreamBooth + SDEdit | Yes | Yes |

In my 1,000-step run, results were best around steps 600–800. Before that the subject was generic, and later the model began copying its training photos.

## Forensics: membership inference

A fine-tuned model predicts noise more accurately on images it has already seen. For each candidate image I add noise, measure the model's prediction error (MSE), and split the scores into two groups with K-Means.

![Prediction error for six images, split into two groups](images/membership_inference.png)

The six candidates split into two separate groups: `e`, `b` and `f` were flagged as training images (loss 0.067–0.072) and the others as unseen (0.098–0.113).

## Usage

Open `personalization_and_forensics.ipynb` in Google Colab with a GPU and supply your own photos. The forensics section also needs a fine-tuned LoRA checkpoint and candidate images.

## Notes

- The notebook is based on a template from the course staff, and training uses the Hugging Face Diffusers DreamBooth LoRA script. The membership-inference section is my work.
- The training photos, and images generated from them, are left out for privacy.
- The test covers only six images, and K-Means always produces two groups, so this is a demonstration rather than a general detector.

---
Built for the Image Processing course (67829) at the Hebrew University of Jerusalem.
