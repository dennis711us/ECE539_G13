# Notes2Quiz: Handwritten Study Notes Assistant

Team G13, ECE 539. By Carol Dai, Dennis Kaduk, and Samuel Ellingson.

Notes2Quiz takes a photo of handwritten English lecture notes and turns it into a Markdown study guide. The guide has organized notes, a short summary, review tips, and a self-test quiz with answers.

## How it works

The project is a pipeline with four steps:

1. **Text detection.** A fine-tuned PaddleOCR detector (PP-OCRv6 small) finds the words in the photo. We trained it on the IAM Handwriting Database.
2. **Crop and order the words.** Each detected word is cut out of the image. The words are then sorted into reading order (top to bottom, left to right).
3. **Text recognition.** A frozen PaddleOCR recognizer (PP-OCRv5 server) reads the text in each word crop. We do not train this model.
4. **Study guide and quiz.** A frozen Qwen3-1.7B language model turns the recognized text into a Markdown study guide.

```
photo -> detection -> crop + order -> recognition -> Qwen3-1.7B -> study_guide.md
```

## Quick start (Google Colab)

You need a Google account. No local setup is needed.

1. Open `final/Notes2Quiz_4stages_paddleocr_cpu.ipynb` in Google Colab.
   Link: https://colab.research.google.com/github/dennis711us/ECE539_G13/blob/main/final/Notes2Quiz_4stages_paddleocr_cpu.ipynb
2. Set the runtime to a GPU (Runtime > Change runtime type > T4 GPU).
3. Run all cells from top to bottom. The first cells install the packages, which takes a few minutes.
4. When asked, upload a photo of your notes. You can try `note.jpg` from this repo.
5. At the end, the notebook saves `study_guide.md` and offers it for download.

Notes:
- The notebook clones this repo to find our fine-tuned detection model, so the repo must stay public.
- In this notebook, detection and recognition run on the CPU and Qwen runs on the GPU. This avoids library conflicts between PaddlePaddle and PyTorch.

## Repository structure

| Path | Content |
| --- | --- |
| `P1/` | Part 1, text detection: IAM data preparation, PaddleOCR fine-tuning notebook, training config, the fine-tuned detection model, and test results (`IAM_test_set_detection_results.csv`) |
| `P2/` | Part 3 code, text recognition script (`recognition.py`) |
| `P3/` | Part 4 code, Qwen3 study guide notebook |
| `final/` | The full pipeline notebook, an example output (`study_guide.md`), and older versions |
| `note.jpg` | Example photo of handwritten notes |
| `TeamBrief.md` | Our original project proposal |

## Example output

See `final/study_guide.md` for a study guide that the pipeline made from `note.jpg`.

## Results so far

- Detection on 40 IAM test forms: precision about 94%, recall about 84%.
- Recognition is the weakest step on our own notes. The frozen model makes many mistakes on handwriting and formulas.
- The language model can write wrong or made-up answers when the recognized text is noisy.

## Limitations

- The detector was trained and tested on IAM, which is normal handwritten prose. Lecture notes with equations are different, and we did not measure detection on them.
- The recognizer is not trained for handwriting or math. We did not measure its error rate.
- Word ordering is a simple rule (group by line, sort left to right). It fails on fractions, indices, and side notes.
- We tested the full pipeline on only a few images and did not measure the quality of the quiz questions.
- Qwen3-1.7B is small. It can state wrong facts in a confident way, and the "supporting evidence" in the quiz is not always a real quote from the notes.
- Mistakes add up along the pipeline: missed words, then recognition errors, then language model errors.

## Ideas for future work

- Use a recognizer trained on handwriting (for example fine-tuned on IAM).
- Recognize whole text lines instead of single words.
- Remove words with low confidence before sending the text to the language model.
- Check quiz answers against the original notes.

## Credits and resources

- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- Qwen3-1.7B: https://huggingface.co/Qwen/Qwen3-1.7B
- IAM Handwriting Database: https://fki.tic.heia-fr.ch/databases/iam-handwriting-database
