# Russian Document OCR

**English** | [Русский](README.ru.md)

## The task

Extract Russian text from uploaded document images while preserving reading order.

**Data privacy was a requirement.** At runtime, both YOLO and TrOCR can run locally on the customer’s infrastructure; the pipeline does not send documents to external OCR services.

## How it works

1. **Word detection.** A YOLO model locates words, including short prepositions. The system crops each detection and records its coordinates.
2. **Text recognition.** I fine-tuned an English Microsoft TrOCR model on Russian examples to transcribe the crops.
3. **Reading order.** The crop coordinates are used to put the recognized words back into order.

Fine-tuning used over 100,000 word images: about 30,000 crops from real documents and more than 70,000 synthetic examples. The synthetic data varied fonts, character sizes, and noise levels.

## Examples

The model output appears above each input crop. In example 39, the model reads the form label but changes the number sign, capitalization, and spacing. These are saved examples, not an accuracy estimate on an independent test set.

![Six Russian OCR examples with model predictions above the input crops](ocr-examples.png)

[All 62 recognition examples (PDF)](https://drive.google.com/file/d/1XYoFscQ4pfROs2V2urCW5sBcWy2bnPNM/view?usp=drivesdk)

Sergei Kondratov
