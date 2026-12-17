# When Machines Mislead: Human Review of Erroneous AI Cheating Signals

- **Authors**: William Belzak, Chenhao Niu, Angel Ortmann Lee (Duolingo, Inc.)
- **Venue**: Proceedings of the Artificial Intelligence in Measurement and Education Conference (AIME-Con) – Volume 2: Works in Progress, pages 90–97, October 27–29, 2025
- **PDF**: https://aclanthology.org/2025.aimecon-wip.11.pdf
- **Retrieved**: 2026-12-17

## Abstract (from paper)

Artificial intelligence (AI) systems are increasingly used to monitor high-stakes online exams, but false positives raise concerns about fairness and validity. To study how human reviewers handle erroneous AI alerts, we intentionally faked “copy-typing” signals and embedded them into authentic exam sessions without proctors’ awareness. In two experiments, proctors evaluated these fake signals as part of their normal review process. Study 1 established baseline rejection rates, while Study 2 tested revised guidelines emphasizing corroborating evidence of misconduct. Proctors rejected many fake signals (50–71%), though a notable percentage were still accepted. Rejection rates varied somewhat across test-taker nationalities, and the revised guidelines were associated with more consistent decisions across groups. Guideline updates significantly increased rejections of fake signals but also modestly increased rejections of genuine ones, reflecting a tradeoff between reducing false positives and avoiding false negatives. These findings demonstrate the importance of clear guidance and structured oversight in supporting effective human–AI collaboration in exam security.

## Key facts and excerpts

- Copy-typing model: the paper says the estimated false positive rate on sessions where test takers were not copy-typing is about 1%, representing the upper bound of false positives in the absence of human validation; it refers to Niu et al. (2025) for architecture, feature engineering, and performance.
- Study 1 was conducted from January 30 to February 13, 2025, using the original guidelines.
- On March 28, 2025, the guidelines were revised to remove “irregular typing patterns” as a criterion, add “presence of an external resource,” and instruct proctors not to apply a copy-typing flag unless suspicious behaviors were observed in the video evidence.
- Study 2 was conducted from July 15 to July 31, 2025, with the revised guidelines.
- Each study randomly selected N = 170 test sessions that met three conditions: no copy-typing signal was triggered, no misconduct was identified by proctors (all test takers had received certified scores), and the sessions had not been escalated to secondary review. Different sessions were sampled for the two studies.
- All signals were intentionally faked; proctors were not told that any alerts had been faked. The test takers had already received certified DET scores, so their results were unaffected.
- Results: model-implied percentage of proctors rejecting fake copy-typing signals was 50% in Study 1 and 71% in Study 2; the estimated effect of the revision is β1 = 0.880 (p = .001) on the log-odds scale.
- Results: rejection of genuine copy-typing signals was 9% (Study 1) → 13% (Study 2); a small but statistically significant increase (p = .003).
- Nationality: in Study 1, Chinese test takers were significantly less likely than Western test takers to reject fake signals (β = −2.230, p < .001); Indian test takers were marginally lower (p = .088). In Study 2, Chinese test takers were no longer significantly different from Western (p = .187), while Indian test takers were significantly lower (p = .029). Between-study rejection rates increased significantly for Chinese test takers (p = .001), but not significantly for Western (p = .104) or Indian (p = .303) test takers.
- Limitations (from paper): the two studies were conducted on different sets of test sessions and several months apart; unobserved differences in session characteristics or other contextual changes may have contributed to the observed effects, making it difficult to attribute differences solely to the revised guidelines. For genuine signals, ground truth is uncertain; higher rejection rates may reflect dismissing false positives or overlooking true positives. Scope is limited in sample size, signal type, and fake copy-typing signals; other alert types may pose different challenges.
