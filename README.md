Notebooks from the Alpha AI.

## Challenges

### 🗓️ [AI-Based Task Scheduling Problem (AITSP)](./ai-task-scheduling/)

Flow shop scheduling. Given N jobs and M machines, find the job ordering that minimizes total completion time. I ended up building a hybrid meta-heuristic combining NEH, Iterated Greedy, ABC and Harmony Search across 24 instances ranging from 10x5 to 100x20.

### 🔤 [AI Sentence Meaning Similarity (AISM)](./sentence-similarity/)

Paraphrase detection. Do these two sentences mean the same thing? Used `all-roberta-large-v1` to embed sentence pairs then trained a logistic regression classifier on top of the embeddings.

### 🔬 [Histopathology 7-Class Tissue Classification](./histopathology/)

Classify microscopy tissue slides into 7 categories. Pretrained backbone from `timm`, augmented with `albumentations`, evaluated with Cohen's Kappa.

### 💧 [Find the Water](./find-the-water/)

Segment water bodies from satellite imagery, pixel by pixel. Tried two approaches: a direct segmentation pipeline from scratch, and loading pretrained weights from a DeepLab model specifically trained on water bodies. The second one was more of an adventure than expected.

