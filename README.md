# ![Neurosymbolic Modeling of Mixed-Gamble Decisions. Cognitive process scores and learned corrections.](assets/overview.png)

<p align="center">
  <a href="#model">Model</a> · <a href="#prediction">Prediction</a> · <a href="#rule-compliance">Rule compliance</a> · <a href="#explanation-stability">Explanation stability</a> · <a href="#data-sources">Data sources</a>
</p>

This study examines whether models that predict the same risky choice assign similar contributions to their components. The proposed model combines a cognitive process score with a learned neural correction to predict four ordered responses from strong rejection to strong acceptance. In the recorded evaluation, the model’s outputs could be reconstructed from its components with small numerical errors. Across fits, the combined score retained its sign more often than the neural correction.

## Model

A frozen drift-diffusion model (DDM) produces a cognitive score **c** for the accept/reject decision. A bounded neural branch adds a correction **δ**. The ordinal decoder uses **r = c + δ** and history-dependent thresholds to assign probabilities to the four ordered responses.

![Model architecture. Offer and history feed a frozen DDM and a bounded neural branch. Their scores are combined and decoded using history-dependent thresholds.](assets/architecture.png)

*Figure 1. The middle threshold is fixed at zero. With score and temperature held fixed, the outer thresholds redistribute probability between strong and weak responses within each choice direction.*

## Prediction

Adding the neural correction reduced binary negative log-likelihood (NLL) relative to the DDM on both datasets. On NARPS, the matched-information softmax comparison achieved lower calibrated four-category NLL than the proposed ordinal head.

![Raw binary NLL for the frozen DDM and the proposed model. On NARPS, 0.352845 versus 0.295343. On the external dataset, 0.452249 versus 0.290681.](assets/prediction.png)

*Figure 2. Uncalibrated binary NLL at temperature T = 1. Lower values indicate better probabilistic predictions for the observed choices.*

| NARPS four-category comparison | Calibrated NLL ↓ |
| --- | ---: |
| Proposed ordinal model with the cumulative derivative penalty | 0.739650 |
| Matched-information softmax with the same type of penalty | 0.722967 |

## Rule compliance

The symbolic penalty encourages higher gains and lower losses to shift cumulative probabilities in the expected directions. Figure 3 compares the penalized head with the corresponding rule-free head. The reduction is measured at recorded offers using local derivatives.

![Local gain and loss direction violations for the rule-free and rule-penalized heads on NARPS and the external data. All four violation rates decreased with the penalty.](assets/rule-compliance.png)

*Figure 3. Violation rates are percentages of evaluated trials, aggregated with equal participant weight. The comparison measures local directional behavior at observed inputs.*

## Explanation stability

The two panels distinguish variation across inner data splits from variation across second-stage training seeds on a fixed split. In both regimes, the combined score **r** was more stable in sign than the neural correction **δ**.

![Full sign agreement across five fits. Across splits: combined score 94.79%, correction 67.59%. Fixed split: combined score 95.95%, correction 79.86%.](assets/sign-agreement.png)

*Figure 4. Each regime evaluates five fits on each of the same 864 source trials. The fixed-split regime holds the participant split, DDM and hyperparameters fixed while varying the second-stage seed.*

| Independent reconstruction check | Maximum absolute error |
| --- | ---: |
| Combined decision score | 4.77 × 10⁻⁷ |
| Four-category probabilities | 1.23 × 10⁻⁷ |

Reconstruction error measures how closely the recorded components recover a fitted model’s outputs. Sign agreement measures how consistently independently fitted models assign directions to those components.

## Data sources

| Dataset | Participants | Evaluation |
| --- | ---: | --- |
| [NARPS · ds001734 v1.0.5](https://openneuro.org/datasets/ds001734/versions/1.0.5) | 108 | Four ordered responses and binary accept/reject |
| [Mixed-gambles task · ds000005](https://openfmri.org/dataset/ds000005/) | 16 | External binary accept/reject |
