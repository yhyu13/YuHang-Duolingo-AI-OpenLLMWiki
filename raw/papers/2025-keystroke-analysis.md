# Keystroke Analysis in Digital Test Security: AI Approaches for Copy-Typing Detection and Cheating Ring Identification

- **Authors**: Chenhao Niu, Yong-Siang Shih, Manqian Liao, Ruidong Liu, Angel Ortmann Lee (Duolingo, Inc.)
- **Venue**: Proceedings of the Artificial Intelligence in Measurement and Education Conference (AIME-Con) – Volume 2: Works in Progress, pages 107–116, October 27–29, 2025
- **PDF**: https://aclanthology.org/2025.aimecon-wip.13.pdf
- **Retrieved**: 2026-12-17

## Abstract (from paper)

In high-stakes remote exams like the Duolingo English Test, sophisticated cheating methods such as copy-typing from external sources and the operation of organized cheating rings pose significant security threats. We introduce a two-pronged, content-agnostic approach that analyzes behavioral data to address these issues. For copy-typing detection, we present a sequence model that combines 1D convolutional layers with a Transformer encoder, which captures both local and long-range dependencies in keystroke dynamics to distinguish between organic and transcribed typing, outperforming tabular and other sequential baselines. For cheating ring identification, we propose a deep metric learning framework that generates a unique behavioral embedding for each test session using both keystroke and mouse dynamics. The model outperforms a traditional statistical baseline in linking test sessions completed by the same individual. Together, these AI-driven methods provide a powerful and scalable toolkit for safeguarding the integrity of remote assessments.
