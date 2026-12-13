## Baby Cuteness Prediction: An ML and Cognitive Science Project

This project started as my final presentation for COGS 111 (Beauty in the Brain) at UCSD. It is based on Konrad Lorenz's proposed Baby Schema: a set of infantile facial features, like large eyes, a high forehead and round cheeks, that elicit positive emotional and caregiving responses in adults. After the class, I wanted to see whether a computer vision model could pick up on what people find cute, so I built a pipeline to predict human cuteness ratings from infant face images.

I used ResNet18, a convolutional neural network (CNN) pretrained on ImageNet, as a feature extractor. CNNs are good at recognizing edges and textures, which makes them a reasonable fit for detecting subtle differences in infants' facial features.

## Data
- 55 standardized infant face images with mean cuteness ratings from the Japanese Cute Infant Face (JCIF) Dataset (link in Citations)
- The images and ratings are not included in this repo. To run the notebook, download them from JCIF and put them in a `Baby_Schema` folder in Google Drive with a `baby_faces/` image folder and a `cuteness_scores.csv` file

## Methods
- Extracted 512-dimensional embeddings for each image using pretrained ResNet18
- Trained ridge regression (a regularized linear model) on the embeddings at several regularization strengths
- Evaluated with 5-fold cross-validation against a baseline that always predicts the mean rating

## Results
- Baseline MAE: 0.3416
- Best model MAE: 0.2805 (α = 100), about 18% lower than the baseline
- The model beat the baseline at every regularization strength tested
- Best mean R² was about 0.03, so the features carry some signal about rated cuteness, but the effect is weak
- With only 55 images, these results are noisy. The model may also be picking up things like expression or lighting rather than baby schema features specifically

## Next Steps
- Build a larger dataset of infant faces. The current images are all Japanese infants, so adding infants from other backgrounds would help the model generalize
- Add juvenile and adult animal faces, to test whether the same features drive cuteness ratings across species
- Test which specific facial features (eye size, forehead height, face roundness) the model is relying on

## Skills
- Computer vision (PyTorch, ResNet)
- Linear models (ridge regression, cross-validation)
- Cognitive and psychological data analysis
- Interdisciplinary research documentation

## Files Included
- `Baby_Schema_Notebook.ipynb`: the full analysis (runs in Google Colab)
- `Baby_Schema_Presentation.pdf`: my COGS 111 presentation on baby schema research

## Citations
Nittono, H., Ohashi, A., & Komori, M. (2022). Creation and Validation of the Japanese Cute Infant Face (JCIF) Dataset. *Frontiers in Psychology*, 13. https://doi.org/10.3389/fpsyg.2022.819428