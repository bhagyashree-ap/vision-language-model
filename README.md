# CLIP: Vision Language model

<!-- DATASET -->
![Dataset](https://img.shields.io/badge/Dataset-Flickr8K-4169E1)
![Task](https://img.shields.io/badge/Task-Image--Text_Retrieval-1E88E5)
![Data Split](https://img.shields.io/badge/Data_Split-80%2F20-1E88E5)
![Image Resolution](https://img.shields.io/badge/Image_Resolution-224x224-00ACC1)

<!-- INFRASTRUCTURE -->
![GPU](https://img.shields.io/badge/GPU-NVIDIA_A100-76B900)
![Infrastructure](https://img.shields.io/badge/Infrastructure-NYU_HPC-2979FF)

<!-- MODEL ARCHITECTURE -->
![Architecture](https://img.shields.io/badge/Architecture-CLIP-8E44AD)
![Image Encoder](https://img.shields.io/badge/Image_Encoder-ResNet50-2EAD63)
![Text Encoder](https://img.shields.io/badge/Text_Encoder-DistilBERT-2EAD63)
![Pretrained Models](https://img.shields.io/badge/Pretrained_Models-Enabled-2EAD63)
![Projection Head](https://img.shields.io/badge/Projection_Head-256D-8E44AD)

<!-- TRAINING -->
![Training](https://img.shields.io/badge/Training-Fine--Tuning-FF6D00)
![Epochs](https://img.shields.io/badge/Epochs-5_Per_Model-FF9800)
![Batch Size](https://img.shields.io/badge/Batch_Size-32-FF9800)

<!-- LOSS & OPTIMIZATION -->
![Loss Function](https://img.shields.io/badge/Loss-Symmetric_Soft--Target_Cross--Entropy-E53935)
![Optimizer](https://img.shields.io/badge/Optimizer-AdamW-FF5722)
![Scheduler](https://img.shields.io/badge/Scheduler-ReduceLROnPlateau-F57C00)

<!-- EMBEDDINGS -->
![Image Embedding](https://img.shields.io/badge/Image_Embedding-2048D-00ACC1)
![Text Embedding](https://img.shields.io/badge/Text_Embedding-768D-00ACC1)
![Shared Embedding](https://img.shields.io/badge/Shared_Embedding-256D-00ACC1)

<!-- RETRIEVAL -->
![Retrieval](https://img.shields.io/badge/Retrieval-Image--to--Text_&_Text--to--Image-2EAD63)

<!-- FRAMEWORK & LIBRARIES -->
![Framework](https://img.shields.io/badge/Framework-PyTorch-EE4C2C)
![Model Library](https://img.shields.io/badge/Model_Library-timm-8E44AD)
![NLP Library](https://img.shields.io/badge/NLP_Library-Transformers-FFD21E)
![Image Processing](https://img.shields.io/badge/Image_Processing-OpenCV_&_Albumentations-1E88E5)


## Highlights
- Built and compared three CLIP vision language models using different combinations of pretrained ResNet and BERT encoders.
- Trained image and text encoders with projection heads mapping features into a shared 256 dimensional embedding space.
- Implemented symmetric soft-target contrastive learning using image-image and text-text similarity.
- Evaluated image-text retrieval using Recall@1, Recall@5 and Recall@10, alongside zero-shot classification across six image categories.
- Achieved 13.1% Recall@1, 36.0% Recall@5 and 50.3% Recall@10 with ResNet50 + BERT-base.
- Achieved 78.7% zero-shot classification accuracy with ResNet50 + DistilBERT.
- Compared encoder scaling and text representation, revealing trade-offs between retrieval performance and zero-shot accuracy.
- Visualized top-5 image retrieval results with cosine similarity scores for natural-language queries.



| Model | Best Result |
| :--- | :--- |
| ResNet18 + DistilBERT | 74.1% zero-shot accuracy |
| ResNet50 + DistilBERT | 78.7% zero-shot accuracy |
| ResNet50 + BERT-base | 13.1% Recall@1 |

Takeaway: A larger encoder did not consistently improve every metric. ResNet50 + BERT-base performed best in retrieval, while ResNet50 + DistilBERT performed best in zero-shot classification.

## System architecture:
Overview of the dual encoder contrastive learning architecture mapping image and text inputs into a shared 256D embedding space for retrieval and zero-shot classification:
<img width="768" height="512" alt="image" src="https://github.com/user-attachments/assets/a13c4ddd-d07d-434a-aca3-9a9d4c8b48fc" />

## Acknowledgments
* Radford et al., [*Learning Transferable Visual Models From Natural Language Supervision*](https://arxiv.org/abs/2103.00020) (OpenAI CLIP)
* Built with `PyTorch`, `timm` and `Hugging Face Transformers`
