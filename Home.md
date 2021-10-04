# User's Guide

1. Foreword
    1. Background
    2. License
    3. Contact
2. Quick Start
    1. A Minimal Annotation Task
3. Run Your Own Copy

## Foreword

MedTator is a serverless web tool that focuses on the core steps related to corpus annotation.

### What does "serverless" mean?

"Serverless" does not mean that you don't need to prepare a server for MedTator (although you certainly can by using other public services), nor does it mean that MedTator is lacking in some annotation functionality. The "serverless" means that MedTator can process data 100% within your web browser and it won't send any information to any server. MedTator won't hide any data or annotation out of your local environment, and it won't save any user operation (e.g., mouse click, key press, etc.). 

### Background

Natural language processing (NLP) and machine learning techniques have been widely applied in practice and research, which usually need to rely on high-quality annotated datasets. Therefore, manual annotation is required to collect additional information from document, and a suitable tool is needed to reduce the intensive labor work. To address this need, many text annotation tools have been developed for a variety of tasks, such as text classification, named-entity recognition, and sequence prediction. 

However, while existing tools provide many powerful features to cover various needs in text annotation, it is still challenging for non-expert users or annotators to leverage these tools in their own research task. Based on the feedbacks from our domain experts and experienced annotators, we propose and implement MedTator to address the challenges.
